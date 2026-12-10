# Prompt: FortiGate Bulk Rule Generator (Flask + Jinja2)

Build a small, self-contained Flask web app called **FortiGate Rule Generator**. It takes CSV uploads (firewall policies and, optionally, address groups) and compiles them into a single, paste-ready FortiOS CLI `.conf` file. It generates only firewall objects and policies. It does not generate interfaces, HA, DNS, NTP, routing, admins, VLANs, DHCP or VIPs.

## 1. Tech stack and structure
- Python 3, Flask, Jinja2. Standard library only otherwise (`csv`, `io`, `re`). No database.
- Layout:
  ```
  rule_app/
  ├── main.py
  ├── Firewall_Template.jinja      (loaded with Environment(loader=FileSystemLoader('.')))
  └── templates/index.html         (Bootstrap 5 + Font Awesome UI)
  ```
- Routes:
  - `GET /` renders `index.html`.
  - `POST /generate` reads the uploads and form fields, renders the Jinja template, and returns the result as a downloadable plain-text attachment named `firewall_rules_compiled.conf` (`Content-Disposition: attachment`).
- Run with `app.run(host='0.0.0.0', port=5000, debug=True)`.

## 2. UI (`index.html`)
Bootstrap 5, clean and professional, with a persistent light/dark theme toggle (saved in localStorage). One `<form method="POST" action="/generate" enctype="multipart/form-data">` containing:
1. **Zone mapping card.** Two text inputs, `wan_zone` (default "WAN Zone") and `lan_zone` (default "IT LAN"). The CSV only ever says `LAN` or `WAN`. These values are the real firewall zone names substituted for them.
2. **Address Groups CSV card** (optional). File input `addrgrp_csv_file`, accept `.csv`. Helper text: headers `Group_Name, Members, Description`. Note that it auto-creates the group and every underlying address object.
3. **Security Policies CSV card.** File input `csv_file`, accept `.csv`.
   - Standard headers: `Policy_ID, Name, Source_Zone, Destination_Zone, Source_IP, Destination_IP, Service, Action, Description`.
   - Optional headers: `Web_Filter, IPS_Sensor, App_Control, SSL_Inspection, SNAT`. Blank cells are safely ignored. `SNAT` takes `enable`.
4. A submit button, "Compile Configuration".

## 3. Backend (`main.py`)

### 3.1 CSV reading, used for both files
- Read the raw bytes. Try `utf-8-sig` first, which strips the Excel BOM. On `UnicodeDecodeError`, fall back to `cp1252`.
- Replace `\xa0` with a normal space.
- Parse with `csv.DictReader(io.StringIO(text, newline=None))`.
- Strip whitespace from every header name.
- Skip blank rows. For policies, skip any row without a `Policy_ID`. For groups, skip any row without a `Group_Name`.
- Read every cell with `str(row.get('Col', '')).strip()` so missing columns and cells never crash.
- Only process an upload if a file was provided and its filename ends in `.csv`.

### 3.2 Multi-value cell cleaning
For Source_IP, Destination_IP, Members and Service cells:
- Replace `\n`, `\r`, `&` and `;` with `,`, then split on `,`. (Alt+Enter line breaks and typos like "10.1.1.1 & 10.1.1.2" must work.)
- Remove ALL whitespace inside each token with `re.sub(r'\s+', '', token)`. This also catches exotic invisible spaces.
- Drop empty tokens. This handles `,,`, leading commas and trailing commas.
- De-duplicate within a single policy or group, keeping order.

### 3.3 `process_ips(token_list, names_list)`
This is one shared function that fills a global `csv_addresses` dict (`name -> definition`). The dict de-duplicates objects across all policies and groups. Classify each token in **this exact order**:
1. **Contains any letter** (`[a-zA-Z]`):
   - If it contains a `.`, it is an FQDN. Name `FQDN_<value>`, definition `{type:'fqdn', value}`.
   - Otherwise it is an existing firewall object or group (e.g. `IPG_NAC`, `Netskope_IPs`). Use the name as-is and **do not create it**.
   - This check must come BEFORE the hyphen check. Otherwise a hostname like `s1-eu.ariba.com` or a group like `AWS-Servers` is wrongly treated as an IP range.
2. **Contains `-`** (IP range):
   - Split on the first `-`.
   - Shorthand: if the right side has no `.` (e.g. `10.1.1.1-45`), build the end IP from the start IP's first three octets plus the right side, giving `10.1.1.45`.
   - Name `Range_<start>-<end>`, definition `{type:'iprange', start_ip, end_ip}`.
3. **Otherwise** it is a subnet or host:
   - Strip any trailing `/` (e.g. `10.80.17.212/`).
   - If there is no `/`, append `/32`.
   - Name = the value with `/` replaced by `_N`, e.g. `10.0.1.0/24` becomes `10.0.1.0_N24`.
   - Definition `{type:'subnet', value}`.

Append the resulting name to the policy's or group's list only if it is not already there.

### 3.4 Address Groups CSV (optional)
Headers: `Group_Name, Members, Description`. Clean the Members cell as in 3.2 and run it through `process_ips`. Store `csv_addr_groups[group_name] = {members: [names], description}`.

### 3.5 Policies CSV
Required headers: `Policy_ID, Name, Source_Zone, Destination_Zone, Source_IP, Destination_IP, Service, Action, Description`.
Optional headers: `Web_Filter, IPS_Sensor, App_Control, SSL_Inspection, SNAT`.

Per row:
- Run Source_IP and Destination_IP through `process_ips` to get `src_addrs` and `dst_addrs`.
- **Zones.** Map `LAN` and `WAN` to the form's `lan_zone` and `wan_zone`. Any other value passes through unchanged.
- **Services.** Clean the cell as in 3.2.
  - If a token has an underscore, it is `<PROTOCOL>_<PORT>`, e.g. `TCP_443`, `UDP_161`, `TCP_8000-8080`. Split on the first `_` and register `csv_services[token] = {protocol, port}`. Port ranges are passed straight through.
  - Tokens without an underscore (`PING`, `ALL`, `HTTPS`) are treated as pre-existing FortiOS services. Reference them but do not create them.
- Build the policy dict with: `id, name, src_zone, dst_zone, src_addrs, dst_addrs, services, action` (lowercased, default `accept`), `description`, `web_filter, ips_sensor, app_control, ssl_inspection`, and `snat` (lowercased).

Pass `csv_addresses, csv_addr_groups, csv_services, csv_policies` to the template.

## 4. Jinja template (`Firewall_Template.jinja`)
Emit blocks in this order, which matches dependency order on the firewall. Skip any block whose data is empty.

1. `config firewall address`. One `edit "<name>"` per object:
   - `iprange`: `set type iprange`, `set start-ip`, `set end-ip`.
   - `fqdn`: `set type fqdn`, `set fqdn "<value>"`. Do NOT fall through to `set subnet`.
   - Otherwise: `set subnet <value>`.
2. `config firewall addrgrp`. `set member "a" "b" ...` (space-separated and quoted, never comma-separated). Add `set comments` only if the description is non-empty.
3. `config firewall service custom`. `set tcp-portrange <port>` for TCP and `set udp-portrange <port>` for UDP.
4. `config firewall policy`. Per policy:
   - `edit <id>`, `set name "<name>"`, `set srcintf "<zone>"`, `set dstintf "<zone>"`. Always quote zone names because they may contain spaces.
   - `set srcaddr` and `set dstaddr` with space-separated quoted names.
   - `set action <action>`.
   - `set nat enable` only if snat is `enable`, `true` or `yes`.
   - `set schedule "always"`.
   - `set service` with space-separated quoted names.
   - `set logtraffic all`.
   - **UTM block**, only if any of web_filter, ips_sensor or app_control is set:
     - `set utm-status enable`.
     - `set ssl-ssh-profile "<ssl_inspection or 'certificate-inspection'>"`.
     - `set webfilter-profile`, `set ips-sensor` and `set application-list`, each only if provided.
   - `set comments "<description>"` only if non-empty. Print it once only.
   - `next`, then `end` after the loop.

Each block ends with `end`.

## 5. Acceptance tests
Use these inputs to verify the app.

**Policies CSV**
```
Policy_ID,Name,Source_Zone,Destination_Zone,Source_IP,Destination_IP,Service,Action,Description,Web_Filter,IPS_Sensor,App_Control,SSL_Inspection,SNAT
10,Standard_Outbound,LAN,WAN,10.0.0.0/8,0.0.0.0/0,"TCP_80, TCP_443, UDP_53",accept,Standard internet access,,,,,enable
11,Messy_Data_Test,LAN,WAN,"10.20.30.40
10.20.30.41 & 10.20.30.42; 10.20.30.43/32",8.8.4.4,"TCP_8080-8085, UDP_ 161, PING",accept,Testing multi-line and typos,,,,,
12,UTM_Strict,LAN,WAN,Grp_Internal_Servers,Grp_Cloud_SaaS,TCP_443,accept,Strict inspection,WF_Strict,IPS_High_Sec,Block_Proxy,deep-inspection,
13,Range_Test,WAN,LAN,1.1.1.1-50,s1-eu.ariba.com,TCP_22,accept,,,IPS_Default,,,
14,Ghost_Commas,LAN,WAN,",10.5.5.0/24,",",10.6.6.0/24,",",TCP_445, UDP_137,",accept,Ghost entries,,,,
```

**Address Groups CSV**
```
Group_Name,Members,Description
Grp_Internal_Servers,"10.1.1.10/32, 10.1.1.20/32, 10.1.2.0/24",Internal servers
Grp_Remote_Branches,"192.168.100.5, 172.16.0.0/16, 10.50.10.1-10.50.10.50",Bare IP and range
Grp_Cloud_SaaS,"login.microsoftonline.com,  api.salesforce.com & 8.8.8.8 ; 1.1.1.1",FQDNs and IPs with odd delimiters
```

Expected results:
- `10.20.30.40` becomes the object `10.20.30.40_N32` with `set subnet 10.20.30.40/32`.
- `1.1.1.1-50` becomes `Range_1.1.1.1-1.1.1.50` with start-ip 1.1.1.1 and end-ip 1.1.1.50.
- `s1-eu.ariba.com` becomes an FQDN object, NOT a range.
- `TCP_ 161` becomes `UDP_161` / `TCP_8080-8085` creates a service with that range. `PING` is referenced but not created.
- Policy 12 gets the UTM block. Policy 13 gets only `ips-sensor`, with the default `certificate-inspection` SSL profile. Policy 10 gets `set nat enable`.
- `zone_map`: with WAN zone "WAN Zone" and LAN zone "IT LAN", policies show `srcintf "IT LAN"` and `dstintf "WAN Zone"`.
- Policy 13 has no `set comments` line. No object or policy member appears twice.
- With no Address Groups file uploaded, the app still works and skips that block.

## 6. Quality requirements
- The code must not crash on missing columns, blank rows, an unexpected encoding, or an absent optional file.
- Keep all parsing logic in `main.py` and all CLI syntax in the Jinja template.
- Add short comments explaining the ordering rules (letters before hyphen, objects before groups before policies).
- Provide all files in full, plus run instructions (`pip install Flask`, `python main.py`).