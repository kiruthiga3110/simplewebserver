# EX01 Developing a Simple Webserver
## Date:28/11/2026

## AIM:
To develop a simple webserver to serve html pages and display the Device Specifications of your Laptop.

## DESIGN STEPS:
### Step 1: 
HTML content creation.

### Step 2:
Design of webserver workflow.

### Step 3:
Implementation using Python code.

### Step 4:
Import the necessary modules.

### Step 5:
Define a custom request handler.

### Step 6:
Start an HTTP server on a specific port.

### Step 7:
Run the Python script to serve web pages.

### Step 8:
Serve the HTML pages.

### Step 9:
Start the server script and check for errors.

### Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

## PROGRAM:
```from http.server import BaseHTTPRequestHandler, HTTPServer

content = """
<!DOCTYPE html>
<html>
<head>
    <title>College Website</title>
</head>
<body>
    <h1>Welcome to My College</h1>
    <p>Department: Computer Science Engineering</p>
    <p>Welcome to our college website!</p>
</body>
</html>
"""

class myhandler(BaseHTTPRequestHandler):
    def do_GET(self):
        print("request received")
        self.send_response(200)
        self.send_header('content-type', 'text/html; charset=utf-8')
        self.end_headers()
        self.wfile.write(content.encode())

server_address = ('', 8000)
httpd = HTTPServer(server_address, myhandler)
print("my webserver is running...")
httpd.serve_forever()
```


## OUTPUT:
<img width="1906" height="1063" alt="Screenshot 2026-11-18 204356" src="https://github.com/user-attachments/assets/116830b3-a43c-42eb-bb86-4dbbeca48754" />



## RESULT:
The program for implementing simple webserver is executed successfully.
