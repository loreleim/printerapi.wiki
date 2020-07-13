# Dev Log for a Print Shop Dashboard

## Day One: Concept
(03 July 2020) Initial idea to make a contactless order, pay and print system for Print Shop/digital-upload-to-processing organizations. Services like Square don't have options for client side upload to a server. And the square service is an added fee for companies to use. I wanted to make a system like Square but give agencies the ability to already work with the payment systems they have in place. Minimizing web payment allowed for security implementation, and potential student card payments. With this idea in mind, I wanted to build a web based dashboard where staff have the ability to view, process, and edit inventory. Further, these mechanics needed some backend data to pull from. Utilization of firebase would allow for real time data. Which is perfect for timestamps and new orders. 

## Day Two: Setup & UX
(05 July 2020) First day was spent setting up the react app, uploading dependencies, and making new folder directories. After the initial backend setup, I went into conceptualizing the flow of the application. The first concept is based off of school pay & print system. Many art & design universities have print labs or specialized studios. This application is intended to give students and staff an alternative to physical printing. This system would remove the process of having to touch a community computer, mouse, or printer touchscreen. It also protects employees by lowering the amount of people coming in and out of the shop. Beyond the contemporary needs of 2020. This ordering system was problematic even before everything went down. Here were some places for improvement: 
1. Orders were being sent via email from staff. No logs were being made. 
2. Running out of media halfway through a print. 
3. Orders being lost in inbox
4. No way to record staff orders vs. student orders
5. Orders getting lost, no way to see if it was finished, or stored away

## Day Three: Pulling Data from Firebase
(06 July 2020) So today was Firebase exploration and getting that working. The first challenge was getting our app to pull from a firebase dataset. I spent many hours reading up firebase, how it works, & how it stores data. I ultimately decided on a [denormalized database](https://firebase.google.com/docs/database/ios/structure-data), a set of data without the typical nested structure. This allowed me to pull data from an unique ID without needing the parent tree it was built in! Conceptually it allows me to do pull data like .ref("uncoated matte text") instead of .ref("/paper/type/uncoated matte text"). Firebase also had [query functions](https://firebase.google.com/docs/firestore/query-data/queries) that allowed me to pull in specific data whenever needed. This would help me when building out forms for the client-side. As much as I understood that, I still spend about 3 hours trying to get data to come through on the application 😭 My error was spending time on outdated YouTube tutorials. Where many tutorials used the .on("value", (snapshot) =>) arrow function...the newest version of Firebase, which used a Cloud based dataset, depended on a new function .onSnapshot. Woohoo, dependable [documentation](https://firebase.google.com/docs/firestore/query-data/listen)! This first test was used with some console.log() calls & it worked (it even live updates with changes to the database)! I've currently built the firebase pull on the ComponentDidMount() event. I will have to investigate and see if its best in a different hook or even app return{}. The next big overhaul was to get the data out of its console.log() form and into a react map.

## Day Four: Displaying Data from Firebase
(07 July 2020) Today was about getting the data from firebase to display via HTML. By the end of the day yesterday, my current algorithm was:
```
chicken.forEach(function (doc) {
 names.push(doc.id);
 descriptions.push(doc.data().description);
 sizes.push(doc.data().size);
 console.log(doc.id, "has the content: ", doc.data());
});
```
This old algorithm was basically me trying to successfully display the firebase data via console.log. BUT the forEach loop was a little problematic. It didn't allow me to assign nested data. It would also cause some problems when I wanted to load data via html with a .map() function. Knowing this, I scrapped the function and started anew. Viewing a couple tutorials I stumbled across an example that utilized the useState hook. I coded out an adaptation as so: 
```
function yeah() {
 const [data, setData] = useState([]);
 useEffect(() => {
  const hello = firebase.firestore().collection("paper").onSnapshot((frick) => {const data = frick.docs.map((doc) => doc.data()); 
  this.setData(data);
  console.log(setData);});
  return () => hello();})
 };
```
TL;DR it didn't work. I kept getting a this.useState is not a function error, no matter what fix would be. From declaring a const test = this; test.useState, or doing a bind(this) the same useState error kept popping up. (yes I had defined a this.state in my constructor, so that couldn't be it either) But even if that was solved I looked at the code and realized by defining a function() I'd have to refresh the page to get it to run again. That was too extra. useState was also one of those methods that don't auto merge any update objects. I needed real time data! Everything came with its negatives, I knew it could be simplified. So I took a step away from the computer and went to the drawing board. I decided I needed something as simple as: **Define an empty array with .state in my constructor. Get the firebase, pull a snapshot, define a const, find a way to replace the array state with the const. **
With that mantra in mind. I went to testing out a new algorithm. I adapted the () => arrow method for my param in the .onSnapshot. Because shorter code is always sexy. And even looked into some ways to get .setState to work. I started small here and just defined an empty array in my constructor. And did a this.setState() in different parts of the Component did mount. I also threw the test into my render to see if it would display the number. Here is an example of what I did.  
```
constructor(props) {
 super(props);
  this.state = {paper: [],};
}
componentDidMount() {
this.setState({ paper: 2 });

render() {
 return (<div className="App"><p>{this.state.paper}</p>....)
```
Doing this helped me understand how the .setState renders. Before this test, I was even having issues with .setState not rendering arrays. (And then I remembered arrays need to be mapped). Getting this simple .setState working helped me better visualize the way my data needed to be properly called up. With this newfound understanding, I was ready to fix the .onSnapshot and get it working. 
```
 .onSnapshot((chicken) => {
  const frick = chicken.docs.map((doc) => ({
   id: doc.id,
   ...doc.data(),}));
```
Combining all those iterations, I finally got it to a working version. This time, I called in my constructor and passed through the props. I defined a this.state which would late be filled in my firebase function. I went through, simplified my function. And called in the data with a spread operator. This spread operator meant I didn't have to rewrite every field from firebase. Instead of having to do "caption: doc.data().description" for every field, I could just "...doc.data()" & use the field names as defined in firebase. Rock n' Roll! 
* ![](https://media.giphy.com/media/QyQB1DHmQ9G41XGRUs/giphy.gif)

## Day Five: Protected Routes, User Accounts, Adding Firebase Data via HTML
(09 July 2020) Taking a break from firebase and jumping into the Router of the app. On a customer level, I know I wanted to make an Order Page, Order Status, and Estimate page. So I got those through a folder structure, set it up in a BrowserRouter, pulled it through my app.js and got the links working in my Nav component. Total bliss, as I got no errors with my setup!
* ![](https://media.giphy.com/media/U2Klm5uV2byKUvEeGv/giphy.gif) 
***
Woohooo, next I wanted to take a look into logins. I knew I wanted to make a dashboard system. Where an admin/worker can edit inventory stock and view orders. This meant I needed to find a way where a login allowed a certain page to load. I could get this done with Firebase's Auth system. So, following a tutorial, I pulled code and made some edits to create a Protected Route. Today was a lucky one, and I got no errors on run. Perfect, so now when anyone goes to the /dashboard page, it will redirect to the login page if a user isn't detected. I'll later have to find a way to manage users, but otherwise this worked great! I told myself no more firebase, but I also wanted to figure out how to ADD data to a firebase collection. So here we go. 
***
I stumbled upon the firebase.set() method. So that when called, this is code would push data to a database. 
```
addPaper() {
 firebase.firestore().collection("paper").doc(`${this.state.PaperName}`).set({
  description: `${this.state.NewDescription}`,
  reams: `${this.state.NewReams}`,
  sheetsPerReam: `${this.state.NewSheetsPerReam}`,
  uses: `${this.state.NewUses}`,
  weight: `${this.state.NewWeight}`,
  });
};
```
I had an error where "react this.state is not defined". After some experience with this happening in the firebase display, I realized it had to do with my function type. I had to push through my props/state. I did this by defining an arrow function instead. 
```
addPaper = () => {....};
```
This worked, but when it .set() to the firebase collection, numbers are saving as strings instead of #'s. Will have to debug. 

## Day Six: Connect Login to User Data
(10 July 2020) Today I wanted to find out a way to display a user's name when logged in. Not only will this give us a little greeting at the top, but it would also allow us to give accountability to orders. Read up on the [Firebase User Documentation](https://firebase.google.com/docs/auth/web/manage-users) and settled on exploring the .auth() method for pulling data. I wasn't too sure where this data was coming from since a user collection wasn't made in my database. So I built a component, pulled it through the dashboard and did a console log to see what info was available. And this was the output: 
```
this is the user: [object Object]
```
Seems like I was missing the .providerData so I did this. I threw some console logs into my componentDidMount()
```
if (user != null) {
 user.providerData.forEach(function (profile) {
 console.log("Sign-in provider: " + profile.providerId);
 console.log("  Provider-specific UID: " + profile.uid);
 console.log("  Name: " + profile.displayName);
 console.log("  Email: " + profile.email);
 console.log("  Photo URL: " + profile.photoURL);
});
```
And seems like the displayName and photoURL printed out as null. Because of the way firebase set up, developers didn't allow more than one thing to be set in the .createUserWithEmailAndPassword(email.value, password.value) params. So technically if I wanted to set a display name or photoURL I could only do so through the firebase console. Not through my html render. 
## Day Seven: Order Status, Order Page, "Hi {currentUser}", Popups
(11 July 2020) 
## Day Eight: Minor Fixes, Search Autocomplete, Order Confirmation
(12 July 2020)
## Day Nine: Hamborgor Menu 
(13 July 2020)