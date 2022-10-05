# For users

## How to use the web page

The web page is probably the easiest method to submit a question, all you have to do is fill in the form located [here](https://triaay249.github.io/JEEPYQREPLYBOT). Once you have filled the form and submitted it, you will either be redirected to an error page where you will have to correct for whatever the error indicates, or you will reach a success page which will contain a link to page where you can track the status of your submission. Your submission will be manually reviewed by the maintainers of this repository and if found to be valid, it will be merged in our database. That's pretty much it, your question is now successfully a part of this repository.

<br><br>
---
<br><br>

# For developers

## The Post Mechanism

The web portion has a lot of components working in sync to make it possible for a question to be posted from the web page to a GitHub issue. Basically the web page (hosted on github pages but it's not really a static page) will load the JSON file from github located in `src/data.json`, then it will use that data to populate the options on the page, i.e., the subject selection and the topic selection tags. When the user submits the form, it will reach the flask server which will check whether the request is valid or not (because people could send a request without the web page), if found valid it will then parse the form into two formats: A human readable format and JSON, both of these will be used to generate the body of the issue which will then be created by using the GitHub API in the repository.

```mermaid
graph TD
    subgraph Github
        DB(JSON Database)
        API(API)
    end    
    subgraph Web Page
        JS[JS loads JSON] --fill values in page from json--> WEB
        JS --fetch--> DB
        DB --receive--> JS 
    end
    WEB(Rendered Page) --submit--> FLASK(Flask Server)
    FLASK --> Redirect{Valid Form?}
    Redirect -->|No| Error[Error Page] --Fill Form Again--> WEB
    Redirect -->|Yes| API
    API --Api creates a new issue containing form data--> CreateIssue(New Issue)
```

I must say that the web branch has become a spaghetti at this point, maybe I'll fix it someday or in the meantime if you have suggestions please do send a PR, that would be really great. I think it also has some security issues that I just didn't want to fix right now.

## The Approval Mechanism

TODO


## The Merge Mechanism

TODO
