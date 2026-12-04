# **A journey through time\! Exploring dates and regression testing in django CMS 🚀**

*Djangonaut Space Session 7 \| Blog 3: Archive grouping logic, editable installations, and regression testing in django CMS.*

\<\!-- Insert my Canva preview image here \--\>

Having explored dynamic README badges and visual accessibility in software documentation during my previous two missions, I was ready to delve deeper into the codebase of django CMS.

My third contribution involved investigating how stories are grouped according to their dates, understanding the underlying implementation, and writing regression tests.

Interestingly, this contribution turned out to be less about fixing a bug and more about establishing whether a reported bug still existed\!

## **Mission 3.0: Archive grouping logic**

The issue that I worked on was in the [djangocms-stories repository](https://github.com/django-cms/djangocms-stories): [Issue \#116 \- Archive grouping logic does not rely on the published date](https://github.com/django-cms/djangocms-stories/issues/116).

The Archive plugin allows stories to be grouped by month and year, making it easier for website visitors to navigate previously published content.

A story can have multiple dates associated with it, including its published date, featured date, and modification date.

**However**, according to the reported issue, the archive grouping logic was not relying on the published date. Consequently, a story could potentially appear under a month or year different from that in which it was published.

**Therefore**, I decided to investigate the existing behaviour through the user interface and subsequently through automated regression tests.

## **Understanding the different dates**

Building on my understanding of content versioning from my [previous contribution](https://github.com/django-cms/user-guide/pull/18), I explored whether publishing a new version of a story changes its published date. I learnt that the published date is typically set when the first version is published and remains unchanged during subsequent updates unless modified manually.

| Version date | Purpose |
| ----- | ----- |
| **Published date** | Indicates when the story was published. |
| **Featured date** | A separately specified date associated with featuring the story. |
| **Modified date** | Indicates when the content was modified. |

I also explored which date should take precedence and which should be used as a fallback when the preferred date is unavailable.

## **Setting up a local django CMS environment**

Rather than immediately modifying the source code, I wanted to observe the behaviour of the Archive plugin in an actual django CMS website.

I set up a local test project and installed a cloned copy of the `djangocms-stories` repository in editable mode.

```
pip uninstall djangocms-stories

git clone https://github.com/django-cms/djangocms-stories.git

pip install -e djangocms-stories
```

### **Git clone versus editable installation**

Whilst working on the local setup, I learnt an important distinction between cloning a repository and installing a Python package in editable mode.

Cloning a repository creates a local copy of its source code.

An editable installation allows the Python environment to use that local source code directly, making changes to Python files available without repeatedly reinstalling the package.

This was particularly useful for experimenting with the archive grouping logic.

## **Investigating the behaviour through the user interface**

Using my local django CMS website, I experimented with stories by varying their published dates and archive status.

I wanted to understand how these changes affected the month and year under which a story appeared in the Archive plugin.

Interestingly, my observations suggested that the reported issue might already have been resolved.

However, manually checking a few combinations through the user interface was not sufficient to establish whether the underlying implementation was consistently behaving as expected.

This led me to automated testing.

## **Regression testing and test-driven development**

The [Django documentation](https://docs.djangoproject.com/en/5.2/intro/tutorial05/#basic-testing-strategies) describes an approach called test-driven development:

> Some programmers follow a discipline called “test-driven development”; they actually write their tests before they write their code.

Regression tests are particularly useful for ensuring that previously resolved bugs are not unintentionally reintroduced.

I added regression tests in two files:

* [`tests/test_managers.py`](https://github.com/django-cms/djangocms-stories/blob/main/tests/test_managers.py) to check the underlying archive grouping logic.  
* [`tests/test_plugins.py`](https://github.com/django-cms/djangocms-stories/blob/main/tests/test_plugins.py) to check the behaviour at the plugin level.

The tests passed\!

But how could I establish that these tests were actually capable of detecting the reported bug?

## **Time Travel: Reintroducing the bug**

I located the relevant implementation in `managers.py` and compared it with the code snippet mentioned in the original issue.

I noticed that the date fields used in determining the month and year had already been changed.

To establish whether my regression tests could detect the original problem, I temporarily reverted the relevant date fields to those mentioned in the issue.

I then ran the tests again.

This time, the regression tests failed\!

I restored the existing implementation and reran the tests. They passed again\!

| Implementation | Regression test results |
| ----- | ----- |
| Existing implementation | Passed |
| Original date fields temporarily restored | Failed |
| Existing implementation restored | Passed |

This demonstrated that the existing implementation addressed the behaviour covered by my tests and that the tests could detect its regression.

## **Third mission accomplished\!**

My third pull request was merged\!

One of my biggest takeaways from this contribution was that resolving an issue does not always require changing the implementation. Sometimes, the contribution lies in investigating existing behaviour, establishing its correctness, and ensuring that it remains correct through automated tests.

From dynamic badges to image processing and regression testing, my journey as a Djangonaut has introduced me to several different aspects of developing and maintaining open source software.

Whilst Djangonaut Space Session 7 is drawing to a close, my journey of exploring and contributing to the Django ecosystem continues\!

## **Acknowledgements**

I would like to extend my sincere gratitude to Fabian Braun, my Navigator, for his technical mentorship; Varun Kasyap, my Captain, for his support throughout the programme; and the Djangonaut Space session organisers for creating this opportunity to learn, contribute, and engage with the Django community.

## **References**

1. [Djangonaut Space](https://djangonaut.space/)  
2. [django CMS ecosystem](https://www.django-cms.org/about-django-cms/ecosystem/)  
3. [djangocms-stories \- GitHub repository](https://github.com/django-cms/djangocms-stories)  
4. [Issue \#116: Archive grouping logic does not rely on the published date](https://github.com/django-cms/djangocms-stories/issues/116)  
5. [Django documentation \- Basic testing strategies](https://docs.djangoproject.com/en/5.2/intro/tutorial05/#basic-testing-strategies)  
6. [Django documentation \- Testing in Django](https://docs.djangoproject.com/en/5.2/topics/testing/)  
7. [Django documentation \- Writing your first contribution for Django](https://docs.djangoproject.com/en/5.2/intro/contributing/)  
8. [pip documentation \- Editable installs](https://pip.pypa.io/en/stable/topics/local-project-installs/#editable-installs)  
9. [djangocms-stories release notes](https://github.com/django-cms/djangocms-stories/releases)

***Happy exploring\!***

\#\# idea dump  
For blog archive group issue \- mentio the process you did...on UI, what combinations yojlu tested, what you observed in that...why you moved to.peogramming checking instead after the UI investigation..

Mention the usage of Django's philosophy of Test driven development...quote the page the paragraph from django website that says this. Then explain the regression tests that you designed...what did you expect to check in each...day that eaxh passef

This as weell as the observation from the ui made me thik ghat the issue might have already heen resilved.  So i tried to find the exact code in the repo gor the function \<...\> . Checked the full function..whetet is us still identical to what the code chubk mention in the issue..noticed that the variable assigned to the two date fields had changed ..  
So i changed those values back to what was mentioned in the issue..ran the tests again..wach failed...and ahain reset the dates and the regression tests lassed. Indicates that the issue us resolved. 

PR got merged.

Mention the release numbers which each of the close PR were released \- do this for each PR

Source for this could be the release notes from that repository