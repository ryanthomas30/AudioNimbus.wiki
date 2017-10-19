Welcome to AudioNimbus! We are delighted to have you join us as a contributor to our project. You will find the necessary instructions below helpful to get our project running. 

1. Project Setup

#### Clone Repo

`git clone https://github.com/ryanthomas30/AudioNimbus.git`

#### Move Into AudioNimbus Folder

`cd ~/AudioNimbus`

#### Install FrontEnd Dependencies

`npm install`

#### Move Into AudioNimbus server Folder

`cd ~/AudioNimbus/server`

#### Install BackEnd Dependencies

`npm install`

#### Add config.js

Add a file called `config.js` containing:

`module.exports={
  secret: '<String>'
};`

*Replace <String> with any string of 10 or more characters
  
#### Install MongoDB

https://www.mongodb.com/download-center?jmp=nav#community

#### Run MongoDB

https://docs.mongodb.com/manual/installation/

Scroll down to "Tutorials" and follow instructions based on operating system. Add `mongod.exe` to your path.

#### Running Applications

In 3 separate instances of terminal/command prompt, please run these commands:

In `~/AudioNimbus` run `npm start`

In `/AudioNimbus/server` run `npm run dev`

Anywhere, run `mongod` 

Open your browser and visit: `http://localhost:3000/`


2. Contributing to our Project

Please create your own branch from develop naming it with the issue number and a keyword. For example, issue #36 was created for deployment, the branch name should be something like "#36 deployment". 


3. Creating a Pull Request

When creating a pull request, please name it according to the issue number. For example, if the issue number is #50, it should be "#50 I changed something". Also, please use keywords like resolves, fixes, and closes, followed by the issue number in the description. You can add all three members of our project as reviewers (ryanthomas30, jorgexelo95,tli27). 




If there are any questions, please feel free to e-mail any one of us or contact us through Ryver. 