# EX01 - Developing a Simple Webserver

## AIM:
To develop a simple webserver to serve HTML pages and display the list of protocols in TCP/IP Protocol Suite.

## DESIGN STEPS:
1. Create HTML content.
2. Design the webserver workflow.
3. Implement using Python.
4. Import necessary modules.
5. Define a custom request handler.
6. Start an HTTP server on port 8000.
7. Run the Python script.
8. Serve the HTML page.
9. Check the server response.
10. Open the browser using http://127.0.0.1:8000.

## PROGRAM:
Implemented using Python and HTML.
```
index.html

from http.server import HTTPServer, BaseHTTPRequestHandler
content = """
<html>
    <title>My Device</title>
    <body>
        <h1 align="left">Name</h1>
        <h2 align="left">ref no</h2>
        <table border="4">
            <caption><h1>Device Specification</h1></caption>
            <tr>
                <th>S.No</th>
                <th>Properties</th>
                <th>Information</th>
            </tr>
            <tr>
                <td>1</td>
                <td>Device Name</td>
                <td>TL15-53M-G2</td>
            </tr>
            <tr>
                <td>2</td>
                <td>processor</td>
                <td>Intel(R) Core(TM) 5 210H (2.20 GHz)</td>
            </tr>
            <tr>
                <td>3</td>
                <td>Installed Ram</td>
                <td>16.0 GB (15.7 GB usable)</td>
            </tr>
            <tr>
                <td>4</td>
                <td>Graphics card</td>
                <td>Intel(R) Graphics (128 MB)</td>
            </tr>
            <tr>
                <td>5</td>
                <td>Storage</td>
                <td>114 GB of 477 GB used</td>
            </tr>
        </table>
    </body>
</html>


webserver.py

from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 40px;
            background-color: #f4f4f9;
        }
        h1 {
            color: #333;
            text-align: center;
        }
        table {
            width: 70%;
            margin: 20px auto;
            border-collapse: collapse;
            background-color: #fff;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }
        th, td {
            padding: 12px 15px;
            border: 1px solid #ddd;
            text-align: left;
        }
        th {
            background-color: #0056b3;
            color: white;
        }
        tr:nth-child(even) {
            background-color: #f9f9f9;
        }
    </style>
</head>
<body>
    <h1>List of Protocols in TCP/IP Protocol Suite</h1>
    <table>
        <tr>
            <th>Layer</th>
            <th>Protocols</th>
        </tr>
        <tr>
            <td><strong>Application Layer</strong></td>
            <td>HTTP, HTTPS, FTP, TFTP, SMTP, POP3, IMAP, DNS, DHCP, Telnet, SSH, SNMP</td>
        </tr>
        <tr>
            <td><strong>Transport Layer</strong></td>
            <td>TCP (Transmission Control Protocol), UDP (User Datagram Protocol), SCTP</td>
        </tr>
        <tr>
            <td><strong>Internet Layer</strong></td>
            <td>IP (IPv4, IPv6), ICMP, IGMP, ARP, RARP</td>
        </tr>
        <tr>
            <td><strong>Network Access (Link) Layer</strong></td>
            <td>Ethernet, Wi-Fi (IEEE 802.11), PPP, Frame Relay, ATM</td>
        </tr>
    </table>
</body>
</html>
"""

class MyHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("Request received from client...")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, MyHandler)
print("My webserver is running on http://localhost:8000 ...")
httpd.serve_forever()


```
## OUTPUT:
The TCP/IP Protocol Suite is displayed successfully in the browser.
![alt text](<Screenshot 2026-12-01 195703.png>)
## RESULT:
Thus, the Simple Web Server was successfully implemented using Python.