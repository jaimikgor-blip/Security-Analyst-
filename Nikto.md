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

nikto -h 192.168.230.167 -Format json -o results.json

- Nikto v2.6.1
---------------------------------------------------------------------------
+ Target IP:          192.168.230.167
+ Target Hostname:    192.168.230.167
+ Target Port:        80
+ Platform:           Windows
+ Start Time:         2026-12-24 11:19:15 (GMT5.5)
---------------------------------------------------------------------------
+ Server: Microsoft-IIS/10.0
+ No CGI Directories found (use '-C all' to force check all possible dirs). CGI tests skipped.
+ 8030 requests: 0 errors and 0 items reported on the remote host
+ End Time:           2026-12-24 11:19:33 (GMT5.5) (18 seconds)
---------------------------------------------------------------------------
+ 1 host(s) tested

vim 

[
    {
        "end_time" : "2016-12-24 11:19:33 +0530",
        "host" : "192.168.230.167",
        "ip" : "192.168.230.167",
        "port" : 80,
        "server_banner" : null,
        "start_time" : "2016-12-24 11:19:15 +0530",
        "vulnerabilities" : 
    }
]
