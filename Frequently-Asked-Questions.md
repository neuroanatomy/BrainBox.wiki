# Welcome to the BrainBox Frequently Asked Questions

* [How do I host files so that they are accessible through BrainBox?](https://github.com/neuroanatomy/BrainBox/wiki/Frequently-Asked-Questions/_edit#how-do-i-host-files-so-that-they-are-accessible-through-brainbox)
* How do I host and include files from Zenodo?
* How do I host and include files from the Open Science Framework?
* How do I host and include files from FigShare?
* [How do I include files from Google Drive?](https://github.com/neuroanatomy/BrainBox/wiki/Frequently-Asked-Questions/_edit#how-do-i-include-files-from-google-drive)
* How do I include files from DropBox?
* How do I include files from IPFS?


## How do I host files so that they are accessible through BrainBox?
Use Zenodo, the Open Science Framework or FigShare. That way your files will have a stable URL and a DOI. People contributing to your project will not risk loosing their work, which would happen if you hosted your files on your Dropbox and then you removed them. In that case, the URL link used by BrainBox would be pointing to a file that doesn't exist anymore.

## How do I host and include files from Zenodo?

## How do I include files from Google Drive?
Once you uploaded your file into a G-Drive folder, you can 

* get the share link. 
    * Make sure that "anyone with this link can view" the file. 
    * Please be aware that if you later remove this file or change its location and its url, you and your collaborators will lose access to the annotations. This is because in BrainBox, annotations are linked to specific URLs.  
* the file needs to be smaller than 30MB, otherwise google will block the download
* the link obtained from g-drive needs to be modified like this:   
    * replace `file/d/` by `uc?id=` and delete `/view?usp=sharing` at the end of the url  
* You can check that if you paste your url in a private window, the file should be downloaded to your computer – then it means it should work in BrainBox :)


