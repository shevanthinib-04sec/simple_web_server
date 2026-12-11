# EX01 Developing a Simple Webserver

# Date:
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = """
<!DOCTYPE html>
<html>
<head>
    <title>My Laptop Info</title>
    <style>
        body{
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            text-align: center;
        }

        h1{
            color: navy;
        }

        table{
            margin: auto;
            border-collapse: collapse;
            background-color: white;
        }

        th{
            background-color: navy;
            color: white;
        }

        th, td{
            border: 1px solid black;
            padding: 10px;
        }

        tr:nth-child(even){
            background-color: #f9f9f9;
        }
    </style>
</head>

<body>

<h1>My Laptop Information</h1>

<table>
    <tr>
        <th>Specification</th>
        <th>Details</th>
    </tr>

    <tr>
        <td>Model Name</td>
        <td>TravelLite TL15-53M-G2</td>
    </tr>

    <tr>
        <td>Operating System</td>
        <td>Windows 11 Home SL + Ubuntu</td>
    </tr>

    <tr>
        <td>Processor</td>
        <td>Intel Core 5 Processor 210H</td>
    </tr>

    <tr>
        <td>Display</td>
        <td>15.6 Inch Antiglare FHD IPS Display</td>
    </tr>

    <tr>
        <td>Webcam</td>
        <td>FHD Webcam</td>
    </tr>

    <tr>
        <td>Memory</td>
        <td>16 GB DDR5 Memory</td>
    </tr>

    <tr>
        <td>Storage</td>
        <td>512 GB SSD</td>
    </tr>

    <tr>
        <td>Battery</td>
        <td>3 Cell 55.2Wh Li-ion Polymer Battery</td>
    </tr>

</table>

</body>
</html>
"""

class MyServer(BaseHTTPRequestHandler):

    def do_GET(self):
        print("Get Request Received...")
        self.send_response(200)
        self.send_header("Content-type", "text/html")
        self.end_headers()
        self.wfile.write(content.encode())

print("This is my Web Server")
print("http://localhost:8000")

server_address = ("", 8000)

httpd = HTTPServer(server_address, MyServer)

httpd.serve_forever()

```
# OUTPUT:
<img width="1842" height="1022" alt="Screenshot 2026-12-11 230622" src="https://github.com/user-attachments/assets/e9439079-73d4-4ca0-b52f-850722a382aa" />

# RESULT:
The program for implementing simple webserver is executed successfully.
