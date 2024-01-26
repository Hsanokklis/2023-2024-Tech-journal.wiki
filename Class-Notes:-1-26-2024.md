### HTTP Messages 

* Three body pats of the HTTP messages 
   * start line 
   * headers 
   * entity body

**Parts of a HTTP Message** 

* The start line and headers are just ASCII text, broken up by lines 
* Each line ends with a two-character end-of-line sequence, consisting of a carriage return (ASCII 13) and a line-feed character(ASCII 10)
   * This end of line-sequence us written **CRLF** 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5d2d5f64-6859-4968-bb89-c7f90ff87a7f)

* The **entity body** or **message body** (or just plain body), is simply an option chuck of data. 
     * Unlike the start line and headers, the body can contain text or binary or can be empty. 
