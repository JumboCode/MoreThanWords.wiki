<h1> Initial Deployment Mechanics </h1> 
<table>
  <tr>
   <td>
   </td>
   <td>Android
   </td>
   <td>iOS
   </td>
  </tr>
  <tr>
   <td>Before Deployment, if possible
   </td>
   <td>
<ul>

<li>Add a splash Screen so users see something before the app is completely loaded – it can be an image Abe designs?

<li>Use AppLoading React component so the home page loads automatically and users are able to see it right away

<li>Preload and cacheAssets

<li>Not necessary, but probably nice to have a privacy policy
</li>
</ul>
   </td>
   <td>Same as Android mostly, with:
<ul>

<li>Take screenshots for the App Store Page
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td>Guidelines/Rules
   </td>
   <td>
    The privacy policy must:
<ul>

<li>clearly state the data you’re gathering.

<li>explicitly state how the gathered data is used.

<li>Be easily accessible within the app with proper disclosure
</li>
</ul>
   </td>
   <td>
<ul>

<li>All iOS apps have to follow the App Store Review Guidelines. Some of the main points are listed here. 

<li>Write a Privacy Policy (or have MTW write one) because App Store Guidelines won’t let us publish without

<li>All iOS apps should be built with the iOS 12.1 SDK or later

<li>Make sure all links work, especially those within the Terms & Conditions/Privacy Policy

<li>Apple rejects app for Bug Crashes if our app crashes a lot

<li>Placeholder code

<li>Requesting Permissions 
<ul>
 
<li>State clearly what we will use data for if we request permissions (which I think we don’t so should be ok?)
</li> 
</ul>
</li> 
</ul>
   </td>
  </tr>
  <tr>
   <td>Before Deploying<br>/Deploying
   </td>
   <td>
<ol>

<li>Set up the Google Console/Play Developer’s account <a href="https://play.google.com/console/u/0/signup">here</a>

<li>Go through the steps after pressing Create App that will take you through telling Google about your app’s details, create a Play Store Listing and more.  

<li>The first deploy will need to be manual. All the steps to manually deploy can be found <a href="https://github.com/expo/fyi/blob/master/first-android-submission.md">here</a>. 

<li>For further releases, we can use the expo command line tool to release new versions and builds. 
</li>
</ol>
   </td>
   <td>
<ol>

<li>Create Apple Developer’s Account, create a new app on the App Store Connect with the same credentials. 

<li>Fill out the primary information and get a new Bundle ID to put in the app.json file under “bundleIdentifer” under “ios”. 

<li>Build on expo cli using “expo build:ios”

<li>The buid will give us back a .ipa file. Download the .ipa file and add it to the Transporter App. We can download the Transporter app from the App store and log in with Developers console credentials. Upload the .ipa file to the transporter app. 

<li>Go to App Store Connect and to Activity->Builds and wait for the uploaded build to finish. 

<li>Go to AppStore->Prepare for Submission, upload the build that just finished and submit for review. 
</li>
</ol>
   </td>
  </tr>
  <tr>
   <td>Payment
   </td>
   <td>$25 – One time registration fee for google console. 
   </td>
   <td>Not 100% sure, but looks like Apple’s Developer’s account costs $99 per year. 
   </td>
  </tr>
</table>