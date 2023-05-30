# Creating a CRIPT Excel Uploader Release

## Checklist
- [ ] add release notes
- [ ] compile GUI for Windows, Mac, and Linux and upload artifact if possible as release assets
     - Unzip the artifact on local computer for Windows to allow users to download and use. 
         > Giving the user something to unzip gives them another obstacle and a chance to have friction. We can just quickly and easily remove that by unzipping it ourselves.
- [ ] add `CRIPT Excel Template` to work with that program
    - Be sure it is tested because we never want to give the user faulty Excel template and have them struggle with it and later have to message us about it
- [ ] add `CRIPT Example Excel Template file` to assets 
    > Be sure the Example template is good and proper


## Note On Excel Templates
When we save the CRIPT template, I've noticed that Excel saves the last box that we selected and the sheet that we were on, so when the user opens the template for the first time they might end up on `Process_Equipment` Column C row 10. 

Something I've done is that I try to go to every sheet do `ctrl + home` to get the selected cell to point to the first available column and row and then come back to the `material sheet` and hit save and then distribute that. It's something small makes the Excel template feel more "mint" when the user opens it for the first time.


## Release Notes
Release notes should be easy for non-technical users to follow and migrate any changes to work with the new releases step by step.

They can be written via hand or automated by GitHub
