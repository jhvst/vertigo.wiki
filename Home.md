Welcome to the Vertigo wiki!

## What is Vertigo?
Vertigo is blogging platform similar to Wordpress, Ghost, Medium, Svbtle or Tumblr. You can make multiple accounts and write multiple posts, which then appear on your front page. You can also make unlisted pages similar to Wordpress, which you can link to navigation with help of HTML coding, similar to Tumblr.

## Is there hosted version of Vertigo available?
No, there is not. You are supposed to run your own instance of Vertigo, but Vertigo is aimed to be easy to install on any platform. Most of the portability comes free because of Vertigo being developed in Go, which compiles to various of different platforms, including Windows, Linux, Mac and to architectures like amd64, i386 and ARM. Database embedding is currently Work-In-Progress, but once that's done it should be fairly easy to get started.

## How is Vertigo's frontend code handled?
The frontend code is powered by Go's template/html package, which syntax is similar to Mustache.js. The template files are in plain HMTL and JavaScript (vanilla) only appears on a few pages, such as the post edit page, where it is used to provide backup for any writings you make. JavaScript in general is aimed to be stripped down as much as possible to provide a better user experience on different devices. That being said, Vertigo works fine even with NoScript enabled.

Vertigo's routes by default can lead to either HTML templates or JSON endpoints depending on what URL is used. This means that as features as implemented, they are both available on /api/ and the normal frontend site. This makes it easy to add your preferred JavaScript MVC's on top of Vertigo. You can also code your own plugins or generate your own widgets from the data accessible from /api/ endpoint. This means that you create users, submit posts and read user data even without writing a single line of Go code. So basically, one could write a SPA application on top of the Go code with only using JavaScript. Whether you want to take that path or just edit the template files found in /templates/ is up to you.

## Why did you make this?
I came frustrated with Wordpress' way of dealing with frontend customization, forcing you to know a lot about PHP and Wordpress' internal API. I initially thought that Ghost might fix that itch, but I soon realized that the JavaScript they use is too advanced for my light knowledge of it. Plus I tried my best to make a theme for it in two days, but I couldn't wrap my head around it.

Vertigo was also supposed to be an option for a school-project I was supposed to work on back then, but ultimately I ended not doing the project at all... After the commits being bit more seldom, I forked the project, turned it into proprietary software and started cherry picking changes to the original codebase. You could say that Vertigo has in-direct funding, but just because I get paid for working on it, I wouldn't straightly recommend it for anyone wanting an application base for their next SaaS or something.

## What's up with the name?
I also play video-games and there's this map called Vertigo in Counter Strike: Global Offensive. I also think Vertigo sounds nice and bears a small taste of development ideologic behind it; I want to keep it simple. No hacks, no gum-code, no workarounds. Just code I feel confident of.