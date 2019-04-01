```
Dim CurlNo as Long ' Notes friendly handles are just integers pointing into an array so Long will do fine.
Dim CulHandle as Double ' Pointer storag for 64bit Domino Linux server
Dim ret_string as String
Dim rc_string as String
Dim username as String
Dim password as String
Dim http_rc as Long
Dim url as String

url = "https://www.google.com"

'Get Notes friendly curl handle (Long)
CurlNo = NotesCurlEasyInit()	

'Get the native curllib handle (pointer) in case you want to call the native curllib functions.
CurlHandle = NotesNativeCurlHandle(CurlNo) 

'Specify URL To Get using native curllib
Call CurlEasySetopt(me.curlhandle, CURLOPT_URL, url)               

'Set Follow redirects option using native curllib
Call CurlEasySetopt(me.curlhandle, CURLOPT_FOLLOWLOCATION, 1)      

'Set options for using authentication
username="JDoe"
password="secret"
Call CurlEasySetopt(me.curlhandle, CURLOPT_USERNAME, username)
Call CurlEasySetopt(me.curlhandle, CURLOPT_PASSWORD, password)

ret_String = NotesCurlEasyPerform(CurlNo) 'Execute perfom using notesfriendly version (no callbacks)
curle_rc = NotesCurlEasyGetLastCurle(CurlNo) 'get the curle errro from the last call (perform)

'Get the HTTP status code from the last perform using the curllib Long signature for 3rd paramater
http_code = NotesCurlEasyGetInfoLong(CurlNo, CURLINFO_RESPONSE_CODE) 

'Get the effective url as a string from the last perform using the curllib char* signature for 3rd paramater
rc_string = NotesCurlEasyGetInfoChar(CurlNo, CURLINFO_EFFECTIVE_URL)

'Cleanup and release the slot and the underlying memory structures for reuse
Call NotesCurlEasyCleanup(CurlNo)
```






