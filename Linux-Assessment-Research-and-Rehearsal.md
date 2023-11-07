## _What the heckerooney is happening and how are ya gonna do it?_

* `web02` will be **DESTROYED** and replaced with `blog02` 
* You will need to configure a new **server** and install `blogging` or `content management` software on it. 

> What is blogging software? 
> * Blogging software is designed for creating and managing blogs 
> * Its primary purpose is to facilitate the creation of indiviudal blog posts 
> * Blogging software is ideal for individuals, hobby bloggers, or small organizations who want to focus on regular, time-sensitive content updates. 


> What is Content management software? 
> * CMS - used to organize and facilitate collaborative content creation (think of making a website on wordpress)
> * Offer a broad range of capabilities for managing content across various types of websites
> * CMS is used to build entire websites, online stores, or any content-heavy digital platform, including blogs. Its purpose is to manage a wide range of content beyond just blog posts, such as pages, images, videos, documents, and more.


*** 

## The Play by Play! 

> **Rehearsal tasks:** 
> * Practice/document installing blogging/content management software on `web02` 
> 
> _Keep in mind that that `web02` will not be accessible so you will need to setup the host (on `ad02`) with an IP under `.11`_ 
> 
> * After joining AD domain, install HTTP server and blog software(with AD account) 
> * demonstrate your working blog 
>
> Apache lab might be helpful if you get stuck: https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Apache-Lab

### Setting up a server 

> This should be done on host `AD02`

1. `nmtui`
1. `10.0.5.10/24` ---> make sure you have CIDR
1. hostname `wiki01-hannelore`
1. Gateway: `10.0.5.2`
1. DNS: `10.0.5.6`



