Welcome. This is the wiki page for Multiple File Manager Application.

# History
Multiple File Manager is new application to handle more feature from previous application [Rename Multiple File](https://github.com/dhanyn10/rename-multiple-file). I realized that, application i've made before is needed more features like what i've added into Multiple File Manager apps, and when i try to create new function/features to Rename Multiple File, this features is doesn't match with this application name. So then i decided to make this improvement applied to Multiple File Manager.

# Features
Multiple File Manager comes with some features from Rename Multiple File and so far as you can found at this [repository page](https://github.com/dhanyn10/rename-multiple-file).  
This Application just added new one features, the feature is __delete duplicated file__
  
below is explanation for every function in Multiple File Manager  
## Rename Multiple File
1. __Delete__ : deleting character that's match to every filename in a folder.  
When you have:
```
file-01.pdf  
file-02.pdf  
file-03.pdf  
```
and you fill the ```delete``` input field with ```file```, then you will have result as follows:

```
-01.pdf  
-02.pdf  
-03.pdf  
```
2. __Replace__ : replace character to any character you want to replace.
When you have:
```
file-01.pdf  
file-02.pdf  
file-03.pdf  
```
and you fill the ```replace > find``` input field with ```file```, and ```replace > with``` with ```goodbooks```, then you will have result as follows:  
```
goodbooks-01.pdf  
goodbooks-02.pdf  
goodbooks-03.pdf  
```
3. __Insert__ : insert character to the beginning(prefix) or the end(suffix) of your filename.  
When you have:
```
file-01.pdf  
file-02.pdf  
file-03.pdf  
```
and you fill the ```insert > before``` input field with ```library - ```, and ```insert > after``` with ``` collection```, then you will have result as follows:
```
library - file-01 collection.pdf  
library - file-02 collection.pdf    
library - file-03 collection.pdf    
```
for this function, you don't must to fill all ```before``` and ```after``` input field.
  
## Manage Multiple File
1. __Delete Duplicated File__ : deleting any file which detected as duplicated file.  
this function will detecting duplicated file just in the recent folder, when you have some file as follows:  
```
doc.txt
doc 01.txt
doc 02.txt
```
or  
```
doc 01.txt
doc 01_0.txt
doc 01_1.txt
doc 01_2.txt
doc 02.txt
doc 02_0.txt
doc 02_1.txt
doc 02_2.txt
```
this application will specify that ```doc.txt``` or ```doc 01.txt and doc 02.txt``` will keep to your computer, and the rest as follows:
```
doc 01.txt
doc 02.txt
```
or
```
doc 01_0.txt
doc 01_1.txt
doc 01_2.txt
doc 02_0.txt
doc 02_1.txt
doc 02_2.txt
```
__will deleted permanently__  

All of this function will work one time for every click to each file.