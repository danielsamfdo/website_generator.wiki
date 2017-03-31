For the Group Website please follow the following instructions

Install the following 
```
pip install scholarly
```

Clone the repo

```
git clone https://github.com/danielsamfdo/website_generator.git
cd website_generator

```

For updating the publications please go to personal_site directory
```
cd personal_site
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

Tests written in the script might fail if there are new entries, please add them in assert_years_entries

Follow the instructions above to generate the publications_content.html
Then copy the file to group_site
```
cp year_publications.html ../group_site/
cd ../group_site
```
Then run the generate script as file
```
./generate.sh -a 2 year_publications.html
```

generate.sh: This script generates the website either as a whole website or a single page. The following are the ways to call it are

To generate entire website
```
./generate.sh -b 1
# Only the above command will generate a zip file named group_site.zip and place all the reqd files in the zip
```

To generate a single webpage, specify the name of the content file from which you want to generate
```
./generate.sh -a 2 bio_content.txt
```


The configuration in the file "generate.sh" that can be changed are
TITLE_PREFIX="ANSR " 

YOUR CONTENT File Names in the following variables inside the script
```
STUDENTS_CONTENT="students_content.txt"
CV_CONTENT="bio_content.txt"
PUB_CONTENT="publications_content.html"
PROJ_CONTENT="projects_content.txt"
ABOUT_CONTENT="about_content.txt"
JOB_CONTENT="jobs_content.txt"
NEWS_CONTENT="news_content_tmp.txt"
```
```
ARRAY=( "home:$ABOUT_CONTENT"
        "publications:$PUB_CONTENT"
        "projects:$PROJ_CONTENT"
        "people:$STUDENTS_CONTENT"
        "jobs:$JOB_CONTENT"
        "news:$NEWS_CONTENT"
      )
```
YOUR HEADER TAB NAMES
```
HEADERFILESNAMES=( "home:Home"
        "publications:Publications"
        "projects:Projects"
        "people:People"
        "jobs:Jobs"
        "news:News"
      )
```
YOUR GENERATED FILE NAMES
```
HEADERURLS=( "home:index.html"
        "publications:publications.html"
        "projects:projects.html"
        "people:people.html"
        "jobs:jobs.html"
        "news:news.html"
      )
```


For adding new Students please add the students details in Students.txt file as in the following example
```
Ph D Students, Test DOE, images/placeholder1.jpg, "http://www.testdoe.com"
```

```
python generate_web_pages.py students
chmod +x generate.sh
./generate.sh -a 2 students_content.txt
```

You should have your new file in people.html

For adding a news content to the group page, add the details in News.txt as in the following example,
```
10, 2013, Research dedicated to mobile device security, https://www.security.com
```
or
```
10, 2013, Research dedicated to mobile device security, 
```

Then run the following

```
python generate_web_pages.py news

./generate.sh -a 2 news_content_tmp.txt
```

You should have your new file in news.html