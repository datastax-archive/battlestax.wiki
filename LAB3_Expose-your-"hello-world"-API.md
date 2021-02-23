# ⚒️ Expose your "hello world" API
### Exercise time: _~20 minutes_

### Objectives

The REST API is `stateless`, and therefore helps functions scale horizontally. Here we will:
* Create test cases to check that our API call is working correctly
* Build the API call to Astra to create a game document, based on the requirements from our test


### What we will cover:

1. [Setup your environment](#1-setup-your-environment)
2. [Make a serverless endpoint using Netlify functions](#2-make-a-serverless-endpoint-using-netlify-functions)
3. [Merge back to master](#3-merge-back-to-master)
4. [Check your deployment in Netlify](#4-check-your-deployment-in-netlify)
5. [Summary](#5-summary)

---

## 1. Setup your environment

### ✅ Step 1a: Launch IDE
***IMPORTANT!** Don't forget to save when making code changes in your IDE or you might not get expected results.*

To code during the workshop you can either use **your laptop** or the **Cloud-based IDE** Gitpod with everything installed.

### Choose **ONE** of the following (GitPod or Local):

---

<details>
  <summary>
    <strong>GitPod online IDE (recommended)</strong>
    <p><i>Here we explain the Gitpod way</i></p>
  </summary>

  > Gitpod is a cloud based IDE based on **Eclipse Theia** very similar to VSCode. You need to authenticate with your **Github** account and GitPod will initialize your workspace, building the solution. To initialize your environment follow the instructions below.
  > 
  > ✔ Open a new tab in your browser and paste in the following partial URL. Do not submit the page just yet.
  > #### 📘 URL to copy
  > ```shell
  > gitpod.io/#
  > ```
  >
  > ![Paste in Gitpod url](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-paste-in-gitpod-url.png?raw=true)
  > 
  > ✔ Now, go to **YOUR** battlestax repository and copy its URL.
  > 
  > ![Copy your repo](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-nav-to-your-repo.png?raw=true)
  >
  > ✔ Finally, paste your repo URL at the end of the gitpod URL combining the two and hit `enter` to submit the page.
  >
  > ![Gitpod full url](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-full-url.png?raw=true)
  >
  > Once started your page should look something like this.
  >
  > ![Gitpod full url](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-launch.png?raw=true)
  >
  > _Notice the blue cube. You may also see some messages about downloading images. It might take a minute for the environment to startup, but if you are seeing this you should be good to go. Move on to the next step._
</details>

#### OR

<details>
  <summary>
    <strong>Local IDE</strong>
    <p><i>Here we explain how to work locally</i></p>
  </summary>

  > ```diff
  > + We assume people working locally are not beginners
  > + They should be autonomous to install a development > environment.
  > ```
  > 
  > Here are the tools you need:
  > - [x] [NodeJS 12.x+](https://nodejs.org/en/download/)
  > - [x] [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
  > - [x] An IDE like [Visual Studio Code](https://code.visualstudio.com/Download) or [Jetbrain WebStorm](https://www.jetbrains.com/webstorm/download/#section=mac) or [Atom](https://atom.io/)
  > 
  > ✔ Clone **_your_** `BattleStax` repository to localhost, use the following command in your terminal to do so:
  > 
  > #### 📘 Command to execute
  > ```shell
  > git clone git@github.com:[your_github_id]/battlestax.git
  > ```
  > ✔  Move to the proper directory
  > #### 📘 Command to execute
  > ```shell
  > cd battlestax
  > ```
  > ✔ Install Battlestax Dependencies. These are specified in the `package.json` file.
  > 
  > #### 📘 Command to execute
  > ```shell
  > npm install
  > ```

</details>

---
### ✅ Step 1b: Check your git remote
First things first. Let's ensure you are working out of the correct repository using `git remote -v`.

_Ensure you are in the `battlestax` directory before running the following commands._

#### 📘 Command to execute
```shell
git remote -v
```

Running this command will display the GitHub repository you are working out of. 

### It SHOULD NOT be using **`DataStax-Examples`**. 

If it is, please kill the GitPod instance you are working out of and start GitPod from the repository you created earlier using the DataStax-Examples template. This will ensure you are on a happy path to pushing your changes to your production site.

### ✅ Step 1c: Configure default remote
We just need to configure the default remote once. Run the below command to set your configuration.

#### 📘 Command to execute
```shell
git config checkout.defaultRemote origin
```

### ✅ Step 1d: Create a local branch for code changes
Create a local branch named `myBranch`

*We'll create a feature branch to record changes locally and then push to master when we're ready to deploy.* 

#### 📘 Command to execute
```shell
git checkout -b myBranch
```

### [🔝](#%EF%B8%8F-table-of-contents)

## 2. Make a Serverless endpoint using Netlify functions

### ✅ Step 2a: Check out the `functions` folder
Each file in our `functions` folder represents a REST API endpoint implemented as a **serverless** function _(we'll get to this in a moment)_. For now, take a look at the `helloWorld.js` file inside the `functions` folder.

![insert](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/insert.png)

At this point, this REST API endpoint is stubbed out. You'll need to fill it out with the code below. If we use this as it, it will simply give us back `{"hello":"world"}`. 

#### 📘 Code to copy
```javascript
exports.handler = async (event, context) => {
  return {
    statusCode: 200,
    body: JSON.stringify({ hello: "world" }),
  };
};
```

### ✅ Step 2b: Test the REST API with a browser
Now that our code is ready it's time to run the application and access our "helloWorld" endpoint.

**NOTE:** BattleStax uses both ports **3000** and **8888**. If you are running this **locally on your machine**, you might want to kill anything using the ports before starting the application. **GitPod** users should not have any conflicts.

#### 📘 Command to execute
```shell
npm run dev
```

This will launch the UI and run the `helloWorld` function in the background.

_GitPod users, you might notice a frowny face image like below. Don't worry! This is not an issue and we'll be previewing our helloWorld function here in just a moment._

![insert](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-uh-oh.png)

### Choose **ONE** of the following (GitPod or Local):

---

<details>
  <summary>
    <strong>GitPod online IDE</strong>
    <p><i>Here we explain the Gitpod way</i></p>
  </summary>

> Since we started the application in the foreground, we'll need to open another terminal window in GitPod to execute the next command. To do so, navigate to **`Terminal`** in the toolbar and choose **`New Terminal`** from the dropdown.
> 
> ![gitpod new terminal](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-new-terminal.png)
> 
> Using your new terminal, **execute the following command** to generate your GitPod endpoint and preview the helloWorld serverless function in GitPod's preview window.
>
> #### 📘 Command to execute
> ```shell
> gp preview "$(gp url 8888)/.netlify/functions/helloWorld"
> ```
> 
> #### 📗 Expected output
> `{"hello":"world"}`
>
> This is our **serverless** function giving us back the "Hello World" example.
>
> *_Notice the port, GitPod generated ID, and the GitPod region in the URL below at each arrow. This should automatically be generated for you when you run `npm run dev`. Just add `/.netlify/functions/helloWorld` on to the end in order to get to the correct endpoint. We've already done this for you above, but it's good to understand where the endpoint URL is coming from._*
> 
> #### 📗 Expected output
> ![test functions output](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-helloWorld-output.png)

</details>

#### OR

<details>
  <summary>
    <strong>Local IDE</strong>
    <p><i>Here we explain how to work locally</i></p>
  </summary>

> #### 📘 Copy and paste into your browser
> ```shell
> localhost:8888/.netlify/functions/helloWorld
> ```
> 
> #### 📗 Expected output
> `{"hello":"world"}`
> 
> This is our **serverless** function giving us back the "Hello World" example.
> 
</details>

---

### ✅ Step 2c: Run the existing unit tests
✔️ Have a look at the `/test/helloWorld.test.js` file. This tests the `helloWorld` function to ensure that we get "world" in our response, and hence we would know that the function is working correctly.

### There is no need to copy this code, it is already implemented for you

![helloWorld test js](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-helloworld-test-js.png?raw=true)

Run the test to try it out:
_**NOTE:** **Local** users may need to open another terminal to run the following test._

#### 📘 Command to execute
```shell
$(npm bin)/jest test/helloWorld.test.js --coverage --setupFiles dotenv/config --testEnvironment node
```

#### 📗 Expected output
![test functions output](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/gitpod-hello-world.png)

### [🔝](#%EF%B8%8F-table-of-contents)

## 3. Merge back to master

### ✅ Step 3a. Commit changes back to GitHub
Now that we've updated our code we need to push these changes back to master and kick off an automated deploy in Netlify. We'll do this by committing our changes locally, pushing them up to our repository, then creating a pull request to merge them back to master.

_Ensure you are executing commands from the `battlestax` directory._

#### 📘 Commands to execute
```shell
git add functions/helloWorld.js test/helloWorld.test.js
```
```shell
git commit -m "Merging helloWorld into master"
```
```shell
git push --set-upstream origin myBranch
```

Once you've pushed your changes go back to your repository in GitHub create a pull request to merge your `myBranch` changes into master. **_Ensure that you are merging back into your YOUR master branch_**.

### ✅ Step 3b. Create a GitHub pull request for your helloWorld changes

Using `Github UI`, merge your new branch to the master using a pull request.

✔️ Select the **`myBranch`** branch in github, then click the **`Pull request`** button on the right
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-2.png?raw=true)

✔️ Verify `base` displays **`base: master`** and `compare` displays **`compare: myBranch`**
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-4.png?raw=true)

✔️ Provide a comment and click `Create Pull Request`

✔️ Once your tests have passed, click on `Merge Pull Request`.
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-7.png?raw=true)

_This is going to take a couple minutes as the merge process will install and run application tests automatically using GitHub actions._

✔️ Click on `Confirm Merge`
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-8.png?raw=true)

Congratulations you are done, it should look something like this
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-9.png?raw=true)

### [🔝](#%EF%B8%8F-table-of-contents)

## 4. Check your deployment in Netlify
At this point you should see that your pull request kicked off a **Deploy Preview** in Netlify. Once all tests have passed you can confirm your merge. 

### ✅ Step 4a. Confirm your deployment
✔️ Browsing `Netlify`, navigate to **`Deploys`**, and see the CI/CD process rolling with our deployments
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-10.png?raw=true)

_Feel free to click on any items in the deploy list to see logs and other useful information about your deployments._
>![Netlify Setup Example](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/setup-github-11.png?raw=true)

Once completed **Netlify** will automatically push the confirmed changes into production. No need to manually deploy anything separately, just push into your repo and production happens.

Finally, you can check that your new `helloWorld` function is deployed and accessible from production.

### ✅ Step 4b. Confirm your serverless helloWorld endpoint on the internetz
Now that we've successfully deployed your **helloWorld** serverless function simply by merging back to **master** in GitHub, we should check that it's actually there and working.

✔️ In **`Netlify`**, navigate to **`Functions`** in the toolbar, then click the **`helloWorld`** function in the list.

_You may need to use your browser `back` button if you checked out some logs from the previous step._
>![Netlify functions](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-functions-helloWorld.png?raw=true)

✔️ Copy the function endpoint from the browser window and paste into a new tab.

>![Netlify functions endpoint](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-functions-helloWorld-endpoint.png?raw=true)

#### 📗 Expected output
>![Netlify functions output](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-functions-helloWorld-output.png?raw=true)

### [🔝](#%EF%B8%8F-table-of-contents)
## 5. Summary

Ok, that was arguably a lot of stuff, but we wanted to break down the process at least once. It might feel like a lot of steps on the first couple runs, but as you get used to it the flow becomes quite natural.

* make changes to your branch
* push those changes back to GitHub
* use a pull request to merge the changes back to master
* CI/CD automatically checks your application using GitHub actions and the Netlify integration
* confirm merge
* changes are automatically pushed to production

In the future, we won't break it down quite so much, but feel free to use this section as a reference as we move forward.

**Before moving on, take a moment to let this sink in. You just deployed an app with a serverless function to production over a globally supported CDN using a full CI/CD pipeline all by merging your code into master. Boom!**

### [🔝](#%EF%B8%8F-table-of-contents)

#### Now let's learn more about Astra and Stargate before moving to the next lab.

<p align="center">
<a href="../../battlestax/wiki/CONCEPT3_What-are-DataStax-Astra-and-Stargate">
 <img src="https://dabuttonfactory.com/button.png?t=NEXT+-+Move+to+Astra+and+Stargate&f=Roboto-Bold&ts=26&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>