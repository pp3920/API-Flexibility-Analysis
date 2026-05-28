1. Over-fetching and Under-fetching
In a traditional REST API, the server decides what data you get, and it always sends the exact same package. This leads to two major problems:

Over-fetching (Getting too much): Imagine you only want to show a user's name on a screen. You ask the server for the user's data, but it sends back their name, email, phone number, address, and signup date. You only needed one piece of information, but you had to waste internet data downloading everything.

Under-fetching (Getting too little): This is the opposite. Imagine you want to show a user's name and their latest blog posts. You ask the server for the user's data, but it only gives you their name. Now, your app has to make a second, separate request to a different link just to get the posts.

How GraphQL fixes it:
GraphQL changes the rules by letting the mobile app or website (the client) make a specific grocery list. Instead of taking a pre-packaged box, the client sends a single request saying, "Give me just the name and the titles of their last three posts." The server sends back exactly what was asked for—nothing more, nothing less.

2. Endpoints and the Schema
REST and GraphQL organize their systems very differently:

REST uses many endpoints (links): To get different things, you have to go to different web addresses. You go to /users for user data, /posts for blogs, and /comments for comments.

GraphQL uses one endpoint: Everything goes through a single address (usually just /graphql). You send a specific query to that one link to get whatever you need.

Why the "Schema" helps developers:
GraphQL uses a Schema, which is basically a strict rulebook or a blueprint of all the data available. It explicitly states things like: "A User always has a text name and a number ID."

This rulebook makes life much easier for frontend developers (the people building the actual app or website). They don't have to guess what data the backend will send them. Because the rules are so clear, they can use tools that automatically check their code for mistakes. If a developer accidentally asks for a piece of data that doesn't exist, their code builder will catch the mistake instantly before the app ever goes live.

3. Caching and Complexity
Caching means saving a copy of data so the app doesn't have to download it from scratch every single time.

Why REST is easier for caching: Because REST gives every piece of data its own unique link (like /users/1), web browsers and internet servers can easily remember it. It’s like putting a sticky note on a specific shelf. If you need user 1 again, the browser just grabs the saved copy from that specific link.

Why GraphQL is harder: Since GraphQL sends all requests to the exact same link (/graphql), standard web tools can't tell the requests apart just by looking at the URL. It requires extra, complicated code on the app to sort out and save the data correctly.

When GraphQL is still worth it:
GraphQL is worth the extra trouble when you are building something highly connected and data-heavy, like a social media feed.

To build a single Facebook or Instagram post, you need the creator's profile picture, the post text, a list of comments, the names of people who liked it, and tags. In REST, your app would have to hop around to 5 or 10 different links to gather all that info, causing the app to lag. With GraphQL, you ask for that entire web of connected data in one single shot, making the app feel much faster and smoother for the user.