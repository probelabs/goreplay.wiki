
First, download the latest Gor binary from https://github.com/buger/gor/releases (we provide precompiled binaries for Linux x64 and Mac OS), or you can compile by yourself [[Compilation]].

Once the archive is downloaded and uncompressed, you run Gor from the current directory, or you may want to copy binary to your PATH (for Linux and Mac OS it can be `/usr/local/bin`). Examples below will assume that you are running Gor from the current directory. 

To start working with Gor, you need to have a web server running on your machine and terminal to run commands. If you are just poking around, you can quickly start the server by calling `python -m SimpleHTTPServer 8000`, this will start simple file server of the current directory on port `8000`. 

Now run this command in terminal: `sudo ./gor --input-raw :8000 --output-dummy=""`
This command says that Gor should listen for all network activity happening on port 8000 and log it to stdout. If you are familiar with `tcpdump`, we going to implement similar functionality. 
You may notice that it will ask for the password: to analyze network Gor need permissions which available only to root users. However, it is possible to configure Gor [beign run for non-root users](Running as a non-root user).

Next make few requests by opening `http://localhost:8000` in your browser, or just by calling curl in terminal `curl http://localhost:8000`. Once you've made a request, you should see that Gor outputs all the HTTP requests and responses right to terminal window where it is running. Gor is not a proxy, you do not need to put one more tool to your critical path, it just silently analyzes the traffic of your application, and do not affect it anyhow.
