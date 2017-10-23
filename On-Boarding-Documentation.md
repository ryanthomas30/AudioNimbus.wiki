Welcome to AudioNimbus! We are delighted to have you join us as a contributor to our project. You will find the necessary instructions below helpful to get our project running. 

## Project Setup

#### Clone Repo

`git clone https://github.com/ryanthomas30/AudioNimbus.git`

#### Move Into AudioNimbus Folder

`cd ~/AudioNimbus`

#### Install Dependencies

`npm install`

#### Add Environment Variables

Add a file called `.env` in the root directory `~/AudioNimbus` containing:

```
MONGODB_URI=mongodb://localhost:auth/auth
SECRET=<STRING>
```

*Set SECRET to any string of 10 or more characters*
  
#### Download MongoDB

https://www.mongodb.com/download-center?jmp=nav#community

#### Install MongoDB

https://docs.mongodb.com/manual/installation/

Scroll down to "Tutorials" and follow instructions based on operating system. Add `mongod.exe` to your path.

#### Running Applications

In 3 separate instances of terminal/command prompt, please run these commands:

In `~/AudioNimbus` run `npm run dev` and `npm run dev-server`

Anywhere, run `mongod` 

Open your browser and visit: `http://localhost:3000/`


## Contributing to our Project

Please create your own branch from develop naming it with the issue number and a keyword. For example, issue #36 was created for deployment, the branch name should be something like "#36-deployment". 


### Creating a Pull Request

When creating a pull request, please name it according to the issue number. For example, if the issue number is #50, it should be "#50 I changed something". Also, please use keywords like resolves, fixes, and closes, followed by the issue number in the description. You can add all three members of our project as reviewers (ryanthomas30,  jorgexelo95, tommy-li). 




If there are any questions, please feel free to e-mail any one of us or contact us through Ryver. 