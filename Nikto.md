# Nikto

apt install nikto  

nikto -h 192.168.230.167    
- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.230.167
+ Target Hostname:    192.168.230.167
+ Target Port:        80
+ Platform:           Windows
+ Start Time:         2026-12-24 11:05:56 (GMT5.5)
---------------------------------------------------------------------------
+ Server: Microsoft-IIS/10.0
+ No CGI Directories found (use '-C all' to force check all possible dirs). CGI tests skipped.
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options
+ 8030 requests: 0 errors and 1 item reported on the remote host
+ End Time:           2026-12-24 11:06:15 (GMT5.5) (19 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested

nikto -h 192.168.230.167 -o nikto_scan_results.txt 
- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.230.167
+ Target Hostname:    192.168.230.167
+ Target Port:        80
+ Platform:           Windows
+ Start Time:         2026-12-24 11:07:14 (GMT5.5)
---------------------------------------------------------------------------
+ Server: Microsoft-IIS/10.0
+ No CGI Directories found (use '-C all' to force check all possible dirs). CGI tests skipped.
+ [007342] /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options
+ 8030 requests: 0 errors and 1 item reported on the remote host
+ End Time:           2026-12-24 11:07:34 (GMT5.5) (20 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested

vim nikto_scan_results.txt 

- Nikto v2.6.1
+ Target Host:    192.168.230.167
+ Target Port:    80
+ GET /:  X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options

grep "^+" nikto_scan_results.txt
+ Target Host: 192.168.230.167
+ Target Port: 80
+ GET /: X-Frame-Options header is deprecated and was replaced with the Content-Security-Policy HTTP header with the frame-ancestors directive. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options: 

nikto -h https://vwad.owasp.org/ -C all -Format json -o owasp.txt 
- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          172.66.157.115
+ Target Hostname:    vwad.owasp.org
+ Target Port:        443
---------------------------------------------------------------------------
+ SSL Info:           Subject:  /CN=owasp.org
                      CN:       owasp.org
                      SAN:      owasp.org, *.owasp.org
                      Ciphers:  TLS_AES_256_GCM_SHA384
                      Issuer:   /C=US/O=Google Trust Services/CN=WE1
+ Platform:           Unknown
+ Start Time:         2026-12-25 13:51:39 (GMT5.5)
---------------------------------------------------------------------------
+ Server: cloudflare
+ Multiple IPs found: 172.66.157.115, 104.20.44.163, 2606:4700:10::6814:2ca3, 2606:4700:10::ac42:9d73
+ [000287] /: Retrieved via header: 1.1 varnish.
+ [000287] /: Retrieved x-served-by header: cache-bom-vanm7210022-BOM.
+ [000287] /: Retrieved access-control-allow-origin header: \*.
+ [999100] /: Uncommon header(s) 'x-proxy-cache' found, with contents: MISS.
+ [999100] /: Uncommon header(s) 'x-github-request-id' found, with contents: 7E44:354A1E:61E0C7:708856:6B2E2154.
+ [999100] /: Uncommon header(s) 'x-github-edge-region' found, with contents: centralindia.
+ [999100] /: Uncommon header(s) 'x-fastly-request-id' found, with contents: cf5b9c530f46467fd3cb4a0972d5c323bc66499f.
+ [999100] /: Uncommon header(s) 'x-served-by' found, with contents: cache-bom-vanm7210022-BOM.
+ [999106] /: Cloudflare detected via cf-ray header. Recommend proxying via Burp or mitmproxy to avoid TLS fingerprint blocks. See: https://github.com/sullo/nikto/wiki/Using-a-Proxy
+ [999100] /icons/: Uncommon header(s) 'x-origin-cache' found, with contents: HIT.
+ [800264] /: cloudflare - Cloudflare detected via banner. Recommend proxying via Burp or mitmproxy to avoid TLS fingerprint blocks if not already proxying.
+ ERROR: *** Error limit (20) reached for host, giving up. Last error: opening stream: ssl connect failed. ***
+ ERROR: *** Consider using mitmproxy to avoid TLS fingerprinting. ***
- STATUS: Completed 1512 requests (~21% complete, ~2.7 minutes left): currently in plugin 'HTTP Headers'
- STATUS: Running average: Not enough data.
+ ERROR: *** Error limit (20) reached for host, giving up. Last error: opening stream: ssl connect failed. ***
+ ERROR: *** Consider using mitmproxy to avoid TLS fingerprinting. ***
- STATUS: Completed 1514 requests (~21% complete, ~2.7 minutes left): currently in plugin 'HTTP Headers'
- STATUS: Running average: Not enough data.
+ ERROR: *** Error limit (20) reached for host, giving up. Last error: . ***
+ ERROR: *** Consider using mitmproxy to avoid TLS fingerprinting. ***
- STATUS: Completed 1515 requests (~21% complete, ~2.8 minutes left): currently in plugin 'HTTP Headers'
- STATUS: Running average: Not enough data.
+ [013587] /: Suggested security header missing: permissions-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Permissions-Policy
+ [013587] /: Suggested security header missing: strict-transport-security. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Strict-Transport-Security
+ [013587] /: Suggested security header missing: referrer-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Referrer-Policy
+ [013587] /: Suggested security header missing: content-security-policy. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
+ [013587] /: Suggested security header missing: x-content-type-options. See: https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Content-Type-Options
+ Scan terminated: 21 errors and 16 items reported on the remote host
+ End Time:           2026-12-25 13:52:23 (GMT5.5) (44 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested

jq '.[].vulnerabilities[] | {id, url, msg}' owasp.txt.json                                                          
{
  "id": "000287",
  "url": "/",
  "msg": "Retrieved via header: 1.1 varnish."
}
{
  "id": "000287",
  "url": "/",
  "msg": "Retrieved x-served-by header: cache-bom-vanm7210022-BOM."
}
{
  "id": "000287",
  "url": "/",
  "msg": "Retrieved access-control-allow-origin header: \\*."
}
{
  "id": "999100",
  "url": "/",
  "msg": "Uncommon header(s) 'x-proxy-cache' found, with contents: MISS."
}
{
  "id": "999100",
  "url": "/",
  "msg": "Uncommon header(s) 'x-github-request-id' found, with contents: 7E44:354A1E:61E0C7:708856:6B2E2154."
}
{
  "id": "999100",
  "url": "/",
  "msg": "Uncommon header(s) 'x-github-edge-region' found, with contents: centralindia."
}
{
  "id": "999100",
  "url": "/",
  "msg": "Uncommon header(s) 'x-fastly-request-id' found, with contents: cf5b9c530f46467fd3cb4a0972d5c323bc66499f."
}
{
  "id": "999100",
  "url": "/",
  "msg": "Uncommon header(s) 'x-served-by' found, with contents: cache-bom-vanm7210022-BOM."
}
{
  "id": "999106",
  "url": "/",
  "msg": "Cloudflare detected via cf-ray header. Recommend proxying via Burp or mitmproxy to avoid TLS fingerprint blocks."
}
{
  "id": "999100",
  "url": "/icons/",
  "msg": "Uncommon header(s) 'x-origin-cache' found, with contents: HIT."
}
{
  "id": "800264",
  "url": "/",
  "msg": "cloudflare - Cloudflare detected via banner. Recommend proxying via Burp or mitmproxy to avoid TLS fingerprint blocks if not already proxying."
}
{
  "id": "013587",
  "url": "/",
  "msg": "Suggested security header missing: permissions-policy."
}
{
  "id": "013587",
  "url": "/",
  "msg": "Suggested security header missing: strict-transport-security."
}
{
  "id": "013587",
  "url": "/",
  "msg": "Suggested security header missing: referrer-policy."
}
{
  "id": "013587",
  "url": "/",
  "msg": "Suggested security header missing: content-security-policy."
}
{
  "id": "013587",
  "url": "/",
  "msg": "Suggested security header missing: x-content-type-options."
}

curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=Apache+2.4.41" | python3 -m json.tool | grep -E "id|description" | head -20
                "id": "CVE-2020-1934",
                "descriptions": [
                        "value": "En Apache HTTP Server versiones 2.4.0 hasta 2.4.41, mod_proxy_ftp puede usar memoria no inicializada cuando al enviar un proxy hacia un servidor FTP malicioso."
                                "confidentialityImpact": "LOW",
                                "confidentialityImpact": "PARTIAL",
                        "description": [
                "id": "CVE-2020-1927",
                "descriptions": [
                                "confidentialityImpact": "LOW",
                                "confidentialityImpact": "PARTIAL",
                        "description": [
                        "description": [
                "id": "CVE-2020-13950",
                "descriptions": [
                                "confidentialityImpact": "NONE",
                                "confidentialityImpact": "NONE",
                        "description": [

