Welcome to the find-sdg-research wiki!

## Editor workflow 

This site uses Github to edit the markdown files and site structure. To start editing go to [the branches page](https://github.com/SDGforskning/find-sdg-research/branches) and create a new branch. You will do all your editing in this branch. 

Link to branches page:

<img width="1058" alt="branch-link" src="https://user-images.githubusercontent.com/1462693/202488204-8045eeab-c459-458e-b859-9dadc1b6cb09.png">

Click "New branch"

<img width="815" alt="click-new-branch" src="https://user-images.githubusercontent.com/1462693/202488556-ff874726-d4d4-4d19-9feb-68daabdbafff.png">

Name and create a branch:

<img width="585" alt="Name and create a branch" src="https://user-images.githubusercontent.com/1462693/202487143-9f7a61ac-c2d7-45e4-9538-806d99a9f7ab.png">

To start editing you first need to click the link for the new branch:

<img width="787" alt="go-to-new-branch" src="https://user-images.githubusercontent.com/1462693/202488995-3f0c8441-de55-4d18-b808-6fb016ab4e68.png">

### Folder structure

The site content is organised under `pages` folder, in .mdx files. These are Markdown files with the possibility to add more advanced stuff (talk to the developer 😄).

The folder structure dictates the URL paths. 

* https://find-sdg-research.vercel.app/help/search-tips is =>
  * `/pages/help/search-tips.en.md`
* The home page is => 
  * `/pages/index.*.mdx`
* The search page is =>
  * `/pages/search.*.mdx`

As you can see there are two files for each page, one in english and one in norwegian (well, doh). 

### Editing a single page

If you navigated to the page you want to edit you under `pages/`,  click the edit button, the pen icon. Now you are in the single page editing mode of Github.

<img width="1058" alt="edit-single-page-button" src="https://user-images.githubusercontent.com/1462693/202490230-9118d04b-407b-4f71-8d1f-b225a64f1cf4.png">

When you have finished making your changes, you can propose changes or _commit_. Choose the *"Create a new branch for this commit and start a pull request"*. This is important, do not try to commit directly 😠.

<img width="1041" alt="propose-changes-in-pr" src="https://user-images.githubusercontent.com/1462693/202491201-b7f295b7-1cc8-41b0-a067-a37026709c53.png">

You will be taken to the "Open a pull request" page where you can add a short description of the change you have done. Click "Create pull request".

<img width="1081" alt="create-pull-request" src="https://user-images.githubusercontent.com/1462693/202491531-473cc8ff-6fbe-4238-95cd-d8d9a684a149.png">

Now this has created a pull request that will test your changes and give you a preview.

<img width="775" alt="preview-link" src="https://user-images.githubusercontent.com/1462693/202492288-541fcac6-39fd-4759-8214-40305d2aed37.png">

The Vercel bot will give you a link to the site preview when the new page is ready. It is the coolest stuff ever.

Does everything look good? 

**Yes**: If everything looks good to you, you can "ask for a review" in the top right hand corner. After the person you ask for a review from looks over your proposed changes, and approves them, the pull request (and your changes) can be merged with main and published to the public. And you are done! 😃 

Why do your changes need to be approved?! When a team work on the same files it is important to keep the project "healthy". This removes some pitfalls. If you are an administrator, you can merge the pull request yourself. This process is being tested. 

**No**: If you realise at this point, actually, you would like to make some more changes to the same file, you do not need to create a new branch or new pull request. You can edit further and commit as long as you are editing *on the same branch* as the pull request - the edits will be added to the pull request automatically, and will generate a new preview (see under; commits marked in red, previews in yellow).

<img width="775" alt="preview-link" src="https://user-images.githubusercontent.com/42732381/205867377-4832167f-9d33-40fd-8bdd-2b55c7c8af7f.png">

After the pull request has been merged, you can delete the branch safely now.

### Advanced editing

If you are editing multiple pages or are changing the site structure and navigation you should use the built in editor. 

You can now either change the `.com` part of the URL to .dev or navigate to the page you want to edit, e.g. under `pages/` and choose "Open in github.dev" in the "pen" options.

<img width="813" alt="open-in-github-dev" src="https://user-images.githubusercontent.com/1462693/202493813-0166c426-72a1-4fd8-885d-7a95801cf583.png">

You will now open the branch in an advanced code editor, the same as the developer uses 👍. 

Github dev (VS Code):

<img width="1032" alt="github-dev-page" src="https://user-images.githubusercontent.com/1462693/202494065-32b7697e-1171-4c5a-a1dd-3a8f170848b1.png">

Commit:

<img width="1096" alt="github-dev-commit" src="https://user-images.githubusercontent.com/1462693/202494418-0cd56950-9861-4652-93c8-633c04f7d04c.png">

Pull request - note that you can create a pull request as a draft if you want to do more commits on it later.

<img width="1098" alt="github-dev-pr" src="https://user-images.githubusercontent.com/1462693/202494480-52b2c36b-a19a-4b7e-ab12-aea12f45f511.png">

## Internal links

Don't link the whole URL. Instead, use the bit after "pages" in the file structure. For example: `For more help about searching [see our search tips](/hjelp/sokehjelp)`. We do not need to specify the language (it detects the existing language settings).

## SDG icons

The icons on the front page, their size, and the links they lead to are controlled from /lib/goals.ts. The images themselves are under /public/images/sdg.

## Editing the banner

This is done in theme.config.tsx. 

Plain text:
```
banner: {
    key: "sdg-v1",
    text: () => {
      return (
        <>
          SDG dataset v1.0 is released! #plain text
        </>
      )
    },
  },
```
Link:
```
banner: {
    key: "sdg-v1",
    text: () => {
    const { locale } = useRouter()
      return (
        <>
          <a href='/accessibility-statement'>{locale === 'en' ? 'Accessibility statement' : 'Tilgjengelighetserklæring'}</a>
        </>
      )
    },
  },
```

## Editing the preview text in search boxes

Navigate to file:
Components > Search > Search.js / HomeSearchBox.js

![image](https://user-images.githubusercontent.com/42732381/208642755-480a6331-a821-4b53-9917-66b6c0d90696.png)

## _meta files

All the folders in `/pages` have `_meta.*.json` files. These control the header navigation and the table of content sidebars and are important for the functionality of the site.

### Homepage _meta.*.json

This controls the header navigation and can hide pages in the navigation or create dropdown menus.

A `_meta.*.json` file has this structure: 

```json5
{
  "sustainable-development-goals": { // the "key" is a file name in the folder minus language code and filetype
    "title": "Om bærekraftsmålene"
  },
  "about-this-service": "Om denne tjenesten", // this is a short form for the page above
  "search-strings": {
    "title": "Søkestrenger"
  },
  "contact": {
    "title": "Kontakt"
  }
}
```

The file name is the same across languages (e.g. contact.no.mdx and contact.en.mdx), and will show as the page URL. Only the title is translated by the meta files.

Why do we need these files? Because the web application needs to know the order of the pages. Re-order the structure by changing the list order in these files.