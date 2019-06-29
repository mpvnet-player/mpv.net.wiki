In order to start a video from Google Chrome the extension _Play with MPV_ can be used.

https://chrome.google.com/webstore/detail/play-with-mpv/hahklcmnfgffdlchjigehabfbiigleji

This extension requires a Python app to be running in the background constantly, that means Python 3 has to be installed.

To start this HTTP server app at system startup a shortcut in the startup folder can be created.

`C:\Users\%username%\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`

The target command line of the shortcut is:

`C:\Windows\pyw.exe <path to script, file extension is py>`

It might be necessary to put the mpvnet folder to the PATH environment variable.

```Python
import sys
from subprocess import Popen
import http.server as BaseHTTPServer

PORT = 7531

class CompatibilityMixin:
    def send_body(self, msg):
        self.wfile.write(bytes(msg+'\n', 'utf-8'))

class Handler(BaseHTTPServer.BaseHTTPRequestHandler, CompatibilityMixin):
    def respond(self, code, body=None):
        self.send_response(code)
        self.send_header("Content-type", "text/plain")
        self.end_headers()
        if body:
            self.send_body(body)

    def do_GET(self):
        url = self.path.split("?",1)[1].split("=",1)
        print(url)
        if url[0] == "play_url":
            url = url[1]
            Popen(['start', 'mpvnet', url], shell = True)              
            self.respond(200, "playing...")
        else:
            self.respond(400)

def start():
    httpd = BaseHTTPServer.HTTPServer(("", PORT), Handler)
    print("serving at port {}".format(PORT))
    try:
        httpd.serve_forever()
    except KeyboardInterrupt:
        print(" shutting down...")
        httpd.shutdown()

if __name__ == '__main__':
    start()
```