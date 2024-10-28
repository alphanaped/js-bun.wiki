Welcome to the js-bun wiki!

* https://www.youtube.com/watch?v=U4JVw8K19uY

# Bun
1. JS and TS Runtime
2. Package Manager
3. Bundler
4. Task Runner
5. Tester ( to test application need test framework )

bun is written in Low Level Fast, Safe and Simple Zig Programming Language which drop-in for c and c++ 

Common Task in Web Development
1. Creating Web Service
2. Manipulating files

bun implement globals like process, buffer etc


`bun.sh`

`bun --version or bun -v` // 1.0.25 dated Oct 22, 24, at 10:21AM

`bun upgrade`

`bun --version or bun -v` // 1.1.32

# framework used with Bun 
express.js, coawa and Elesia.js

# Create a New Project in Bun

1. `mkdir quickstart`
2. `cd quickstart`
3. `bun init -y`
4. `bun run index.ts`

if you want to run using `bun start` then add script in package.js step 4 using start as a key.

# BUN API's
Create Web Server using Bun.serve API like following
1. in index.ts add following
2. `const server = Bun.serve({port: 9999, return, fetch(req){return new Response("Hello from bun server")}});`

`bun start add first bun run index.ts in Package.json under script sub object`

`bunt startWatch add first run --watch run index.ts in package.json under scripts sub object at key startWatch`

`bun startHot add first run --hot run index.ts in package.json under scripts sub object at key startHot`

# .env
create .env file and set port = 9999 and then refer it in index.ts in Bun.serve() api like following

`port: process.env.PORT || 8000 this is old way to refer`
`port: Bun.env.PORT || 8000`

# Routing or Creating Link of Home and Blog page

`const url = new URL(req.url);`

`if(url.pathname === '/') return new Response('home');`

`if(url.pathname === '/blog' return new Response('blog');`

`return new Response('404'); `

# Run a Package without installing it bun x or bunx

`bunx cowsay gmbajwa`
`bunx create react app`

# Bun Package Manager
add, remove, update Packages
## Front End Packages
1. bootstrap
2. sass
3. tailwindcss
4. fontawesome
5. loadash
6. normalize.css

## BackEnd Packages
1. axios
2. react
3. react-dom