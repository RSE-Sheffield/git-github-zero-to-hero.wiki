#

Documenting some of the edge-cases that can cause issues during the training.
Inspired by the [Immich cursed knowledge page](https://immich.app/cursed-knowledge)  

## General

## 0. Intro to Version Control

Nothing yet

## 1. Getting Started With Git and Github

### Unix based OSes don't mind certain characters (e.g. ":") in filenames, Windows really does

Files in a remote repo with these characters in the filename will cause Windows to throw an error message when pulling from the remote repo.  
These will need to be changed on the remote to fix this.  

## 2. Websites With Github Pages

### `index.md` needs to be all lowercase

Putting a capital letter in `index.md` results in a "404: Page not found" error.  
This is likely due to the `md` filename being passed directly to the `html' file, and browsers will look for `index.html` as the default entry-point for a website.


## 3. Cloning and Collaborating

Nothing yet

## 4. Advanced Collaboration through Github

### If a trainee clones the wrong `python_calculator` repo, they should delete the cloned repo and start again

You can't change the url for origin as repos generated from templates will have divergent histories (different init commit hashes)