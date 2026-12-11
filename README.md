# EX01 Developing a Simple Webserver

# Date:21/09/2026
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
 from http.server import HTTPServer, BaseHTTPRequestHandler
        
        content = """
        <html>
        <title>Top Software Industries</title>
        <body>
        <table border="2" cellspacing="10" cellpadding="6">
        <caption>Top 5 Revenue Generating Software Companies</caption>
        
        <tr>
        <th>s.no</th>
        <th>companies</th>
        <th>revenue</th>
        </tr>
        
        <tr>
        <td>1</td>
        <td>Microsoft</td>
        <td>65 billion</td>
        </tr>
        
        <tr>
        <td>2</td>
        <td>oracle</td>
        <td>29.6 billion</td>
        </tr>
        
        <tr>
        <td>3</td>
        <td>IBM</td>
        <td>29.1 billion</td>
        </tr>
        
        <tr>
        <td>4</td>
        <td>SAP</td>
        <td>6.4 billion</td>
        </tr>
        
        <tr>
        <td>5</td>
        <td>symantec</td>
        <td>5.6 billion</td>
        </tr>
        
        </table>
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
# OUTPUT:
<img width="1038" height="470" alt="terminal screenshot" src="https://github.com/user-attachments/assets/6db138d2-8a6e-4f44-bbf1-599bf3f83d3b" />
<img width="572" height="467" alt="simple web server output 2" src="https://github.com/user-attachments/assets/bf987d64-5cdf-4aa0-8de2-011289b3866f" />


# RESULT:
The program for implementing simple webserver is executed successfully.
