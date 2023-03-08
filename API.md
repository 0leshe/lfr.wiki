# How it works
Copmuter open port and broadcast it with Your link. If we have answer we wait if server ready, server chek if file from link exists and then it gives command to start trasmit you file piece by piece. Size of one piece is 8kb. After transmit server send 'end sending' and here is your file :). 
# Base functions
## lfr.request(int:port, string:link, string:path): bool:success, srting:string_succes, string:path
Send a request to server: bool if transmit was success, after reason why error or why success, after path to output file.
## lfr.pull(int:port, bool:inf, table:links): bool:success
Start hosting Your files by links from table on Your port. Bool decides if host will be infinity or one-timed.
## lfr.loadDir(string:path): table:links
Load all dir files to table. Link to file is file name. 
# Table links funcions
### If you call functions from lib use first arg as link table: lfr.copy(table:links, ...)
## links:copy(string:from, string:to): table:output, bool:success
Copy link to one file. Its can be useful when you need 2 links to one file.
## links:rename(string:what, string:towhat)
Renames link to file.