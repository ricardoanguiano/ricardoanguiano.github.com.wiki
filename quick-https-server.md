### Problem

You need to quickly setup an ssl server to share a file over https.

### Solution

Use `openssl s_sserver`.

### Details

1. You have already setup a server key and cert in ~/ssl/server.key and ~/ssl/server.cert.
   This may or may not suit your needs:

     http://www.akadia.com/services/ssh_test_certificate.html

2. Create an empty directory called ~/ssl/data.  Put your secret in ~/ssl/data/file.txt.

3. Run this command from ~/ssl/data:

   `openssl s_server -accept 9090 -key server.key -cert server.crt -WWW`

The command causes openssl to listen on port 9090 for an SSL connection, presents the server certificate, and handles web requests for files in the current directory. If you generated your own self signed server certificate, your client (the browser) will need to indicate trust on the first visit.

### Sample Server Output

<pre>
$ openssl s_server -accept 9090 -key server.key -cert server.crt -WWW
Using default temp DH parameters
Using default temp ECDH parameters
ACCEPT
FILE:file.txt
</pre>

### Sample Client Activity
1. Visit https://example.com:9090/file.txt (or wherever your temporary https server is listening).
2. See file.txt in your browser after https request.