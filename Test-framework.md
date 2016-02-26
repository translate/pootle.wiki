Test environment objects
------------------------

Following objects are created within environment automatically, thus there is no need to use any of fixtures manually.
Get necessary Project, Language, TP, Store, Directory via Django ORM
After every test DB changes will be rolled back.


Users fixtures:
- Parametrize test with request_users and site_users

Languages:
- en
- language0
- language1

If templates language is necessary, use the separate fixture.

Projects:
- project0
- project1
- terminology (empty project)

TPs:
- /language0/project0
- /language1/project1
- /language0/project0
- /language1/project1

TP structure:
- /language0/project0/
     - subdir0/
          - store3.po
          - store4.po
     - subdir1/
          - store5.po
     - store0.po

Store structure:

Submissions:
Suggestions:


Some concerns and questions
---------------------------
- Avoid (session scope) fixtures which parse data/po directory content
- Use temporary test dir for uploading content
- What should be source of this content? (I would prefer auto generated content)
- How to test update_store_from_disk?
- How to test sync when FS can be changed?