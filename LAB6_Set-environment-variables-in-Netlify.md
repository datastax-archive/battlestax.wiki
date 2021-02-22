# ⚒️ Set environment variables in Netlify
### Exercise time: _~5 minutes_

**Objectives**

In this step, we will:
- Set environment variables in Netlify for database connectivity in production deployments

**We will cover:**

1. [Set environment variables in Netlify](#1-set-environment-variables-in-netlify)
2. [Verify your environment variables](#2-verify-your-environment-variables)

### ✅ Step 1: Set environment variables in Netlify

✔ Go back to **Netlify** and navigate to **`Site settings`** in the toolbar, then choose **`Build & deploy`** from the menu on the left.

>![Netlify vars site settings](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-vars-site-settings.png?raw=true)

✔ Scroll down to the **`Environment variables`** section and choose **`Edit variables`**.

>![Netlify vars build edit](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-vars-build-edit.png?raw=true)

✔ Click `New variable` to add each key/value pair, one for each variable listed below.

`ASTRA_DB_USERNAME=battle_user`<br/>
`ASTRA_DB_PASSWORD=battle_password1`<br/>
`ASTRA_DB_KEYSPACE=battlestax`<br/>
`ASTRA_DB_ID=[the value you retrieved above from YOUR database]`<br/>
`ASTRA_DB_REGION=[the value you retrieved above from YOUR database]`<br/>
`GAMES_COLLECTION=games`

### ✅ Step 2: Verify your environment variables

You should now have something like:

![Netlify vars build edit save](https://github.com/DataStax-Examples/battlestax/blob/master/tutorial/netlify-vars-build-edit-save.png?raw=true)

✔ Once complete click **`Save`** and you are good to go.

<p align="center">
<a href="../../battlestax/wiki/LAB7_Implement-a-CRUD-Api-in-Astra">
 <img src="https://dabuttonfactory.com/button.png?t=NEXT+-+Move+to+LAB7%3A+CRUD+API+in+Astra&f=Roboto-Bold&ts=26&tc=fff&hp=45&vp=20&c=11&bgt=unicolored&bgc=15d798" />
</a>
</p>