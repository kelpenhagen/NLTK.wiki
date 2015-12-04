Welcome to the NLTK wiki!

**Important Data Types in Python; the list and the dictionary**
Lists:
Lists are ordered and have beginning and end - we look for a location in a list / locate by order, and the order is fixed

Dictionaries:
Dictionaries have key and a value / locate by key. The order may change, but the keys never change

NLTK uses these two data types


zen of python:
run this:
import this 
(will show a poem by Python creator about Python)

Getting started with Python in Jupyter
1. Run this line to start off:
from __future__ import print_function, division
This will make sure the print function and the division function will carry across old and new versions of Python 

Shortcut keys:
h = help shortcut key
m = turn box into markdown

b - insert cell below
a - inserts a cell above

y - code

Importing Images:
from IPython.display import Image
(then url of image)

Opening the shell / bash
In the main page - head to the shortcut that says "Shell terminals" 
Shell shortcuts:
pwd  - print working directory
ls - list
mkdir name - make directory called name
cd - change dir
cd temp
cd .. (.. = folder above)
-F - what are directories

rmdir temp (remove directory called temp)

ls -a (-a shows all files including those hidden)

git clone (copy of NLTK rep from github) (i.e.: https://github.com/kelpenhagen/NLTK.git)



Creating a list in Python

toby = [1, 4, 6, 7.8]

can store lists in lists 
can be a mix of intergers, strings, etc

barry.append - appends to end of list the value you ask it to  but need add done item at a time...

creating a list from a string 
potatoes = 'kipfler pontiac desiree chat'. split()
(this will take all the names and split them into a list)

for loops

for potatoe in potatoes:
    print(potatoe[0:3])

(this says for the list of things in potatoes - and arbitrarily called potatoe - it will print the 1st and up to but not including the third)

OK to use for strings, but not for floats

conditionals:

The following is for a list named barry
barry [2, 5, -9, 'yellow', 2.3647483, 9.0, 'red', [1, 2, 3]]


##create empty lists
empty =[]
empty2 = []
others = []

for item in barry:
    if type (item) ==str and item in ['yellow']:
        empty.append(item)
    elif type (item) == str and item not in ['yellow']:
        empty2.append(item)
    else:
        others.append(item)
    
print (empty, empty2, others)    


the action is at the start

1. perform an action
2. on something
3. if that item is something
[str(item) for item in barry if type (item) == int ]

**list comprehension - single line for loop**
[x.upper() for x in colours if len(x) >3]

if I want to pass this into a new variable, add the variable to start of the list comprehension

ie:  
newcolour = [x.upper() for x in colours if len(x) >3]

Creating a dictionary:
{} - dictionary curly braces

first_dict = {'name': 'Kelly', 'fave_colour': 'green', 'lives_in': 'Marrickville'}


Loading speeches

wget -O temp.zip http://www.unimelb.edu.au/malcolmfraser/speeches/UMA_Fraser_Radio_Talks.zip && unzip temp.zip && rm temp.zip


sort will resort an original list
sorted will output the list


##

Importing nltk

import nltk
nltk.data.path.insert(0,'user_nltk_dir')
nltk.download("book", download_dir= 'user_nltk_dir')
from nltk.book import*
texts() ##shows texts you have just imported
len(text2) ##length of text / words in text 2
len(set(text2)) ##??

(if you have already loaded it up you can find what directory it is on and point it to that

user_nltk_dir = "user_nltk_dir/"
if user_nltk_dir not in nltk.data.path:
    nltk.data.path.insert(0,user_nltk_dir)


difference between sort and sorted
letters = [ 'e', 't', 'w', 'R', 2, '!']
letters.sort()
letters
[2, '!', 'R', 'e', 't', 'w']
##sorts the letters

sorted(set(text3))[25:35]
[u'Achbor',
 u'Adah',
 u'Adam',
 u'Adbeel',
 u'Admah',
 u'Adullamite',
 u'After',
 u'Aholibamah',
 u'Ahuzzath',
 u'Ajah']

looking at lexical richness
##gives lexical richness / the range of vocab used in text
len(text3)/len(set(set(text3)))
##set gives you the unique elements of that list
gives you a ratio 


from IPython.display import display, clear_output


text4.dispersion_plot (["freedom", "Communism", "fellow", "evil", "Cuba", "Russia"])


##Lexical diversity by lower casing letters - and therefore not double counting them - and removing punctuation

len(set(word.lower() for word in text2 if word.isalpha()))



GLOB
allows to search with wild characters
from glob import glob


##this will close a file even if the file crashes
with open(filelist[0], 'r') as filehandle:

**this will open the whole text
with open (filelist[0], 'r') as filehandle:
    print (filehandle.read())

##will return all text
with open (filelist[0], 'r') as filehandle:
    text = filehandle.read()

text