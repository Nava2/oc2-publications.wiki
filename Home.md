# Welcome

This is the wiki page for information pertaining to the OC2 Lab webpage

## Adding publications

To add more or adjust publications, simply run the nodejs app in this project. 

### Download and Install App

This step is only required if using a fresh machine. 

1. Install npm and nodejs: http://nodejs.org/

1. Clone this project `git clone https://github.com/Nava2/oc2-publications.git`

1. Move to the project directory: `cd ./oc2-publications`

1. Run npm: `npm install` -- this will download and install the required dependencies

### Run App

1. Run the app: `node ./app.js -o PATH/TO/OUTPUT.json INPUT1.bibtex [INPUT2.bibtex...]`

1. Open the output file, and copy the JSON inside. 

1. Open the CMS and open `/js/publications.js`

1. Remove the line: `oc2.publications = [..JSON..];`

    ![Edit /js/publications.js](http://i.imgur.com/y40zypJ.png?1)

1. Add: `oc2.publications = [..NEW JSON..];`

1. Submit the file and publish. 

    ![Publish site](http://i.imgur.com/TyW2sl2.png?1)