For the personal Website please follow the following instructions

Install the following 
```
pip install scholarly
```

Clone the repo

```
git clone https://github.com/danielsamfdo/website_generator.git
cd website_generator
cd personal_site
```

For generating Publications file do the following

The following generates the publications file in publications_content.html
```
python generate_publications_content.py
```

The following generates the actual publication file into publications.html
```
./generate.sh -a 2 year_publications.html
```

To generate the entire website 

There are three main scripts:

# To Generate Publications 

1) dblp_pull.sh : Which pulls all the dblp publications from the user profile page of Professor Arun and places them in dplb.bib

```
chmod +x dblp_pull.sh
./dblp_pull.sh
```

2) generate_publications_content.py : Inside the above file if you require to do a fresh pull from google scholar and then generate publications contents, do the following

Run 

```
python generate_publications_content.py fetch_gs
python generate_publications_content.py
./generate.sh -a 2 publications_content.html
```
Pulling from google scholar does take some time to pull, around 1-3 minutes.


The function that pulls from Google scholar is save_publications_from_google_scholar(). Then generate publications script generates the file for publications_content in publications_content.html

3) generate.sh: This script generates the website either as a whole website or a single page. The following are the ways to call it are

#To generate entire website

```
./generate.sh -b 1
# Only the above command will generate a zip file named personal_site.zip and place all the reqd files in the zip
```

To generate a single webpage, specify the name of the content file from which you want to generate
```
./generate.sh -a 2 bio_content.html
```


# To Generate Students File

For adding new Students please add the students details in Students.txt file as in the following example
```
Ph D Students, Test DOE, images/placeholder1.jpg, "http://www.testdoe.com"
```


```
python generate_web_pages.py students
chmod +x generate.sh
./generate.sh -a 2 students_content.html
```

# To Generate Bio Content File

For adding bio, please add in Bio.txt file 
```
Bio
https://people.cs.umass.edu/~arun/Arun_CV.pdf
Arun Venkataramani is currently an Associate Professor in the Department of Computer Science at the University of Massachusetts Amherst. He completed his PhD in Computer Sciences at the University of Texas at Austin in 2004 and subsequently joined UMass Amherst by way of a Visiting Faculty appointment at the University of Washington. He received his bachelor's degree in Computer Science and Engineering at IIT Bombay in 1999. His research interests are in networked and distributed systems and his current research focuses on mobile and wireless systems, content distribition, Internet architecture, and network security. He is a recipient of an NSF CAREER award and his work has received several best paper awards at venues including USENIX NSDI and ACM CoNEXT.
```


```
python generate_web_pages.py bio
chmod +x generate.sh
./generate.sh -a 2 bio_content.html
```

You should have your new file in bio_content.html


# To Generate Home/About Content File

For adding about, please add in About.txt file 
```
About
https://people.cs.umass.edu/~arun/Arun_CV.pdf
Arun Venkataramani is currently an Associate Professor in the Department of Computer Science at the University of Massachusetts Amherst. He completed his PhD in Computer Sciences at the University of Texas at Austin in 2004 and subsequently joined UMass Amherst by way of a Visiting Faculty appointment at the University of Washington. He received his bachelor's degree in Computer Science and Engineering at IIT Bombay in 1999. His research interests are in networked and distributed systems and his current research focuses on mobile and wireless systems, content distribition, Internet architecture, and network security. He is a recipient of an NSF CAREER award and his work has received several best paper awards at venues including USENIX NSDI and ACM CoNEXT.
```


```
python generate_web_pages.py home
chmod +x generate.sh
./generate.sh -a 2 about_content.html
```

You should have your new file in about_content.html





The configuration in the file "generate.sh" that can be changed are

TITLE_PREFIX="Prof.Arun " 

YOUR CONTENT File Names in the following variables inside the script
```
STUDENTS_CONTENT="students_content.txt"
CV_CONTENT="bio_content.txt"
PUB_CONTENT="publications_content.html"
RES_CONTENT="research_content.txt"
ABOUT_CONTENT="about_content.txt"
CONTACT_CONTENT="contact_content.txt"
```

```
ARRAY=( "about:$ABOUT_CONTENT"
        "research:$RES_CONTENT"
        "publications:$PUB_CONTENT"
        "cv:$CV_CONTENT"
        "students:$STUDENTS_CONTENT"
        "contact:$CONTACT_CONTENT"
      )
```
YOUR HEADER TAB NAMES
```
HEADERFILESNAMES=( "about:Home"
        "research:Research"
        "publications:Publications &amp; Projects"
        "cv:Bio"
        "students:Students"
        "contact:Contact"
      )
```

YOUR GENERATED FILE NAMES
```
HEADERURLS=( "about:index.html"
        "research:research.html"
        "publications:publications.html"
        "cv:cv.html"
        "students:students.html"
        "contact:contact.html"
      )
```
