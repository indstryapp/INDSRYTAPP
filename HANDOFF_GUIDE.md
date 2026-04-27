# INDSTRY Handoff Guide

This guide explains how to open the project, upload it to GitHub, edit it in an IDE, put it online, and later connect it to a real backend.

This version is written for someone who is not deeply technical.

## 1. What this project is right now

This project is a front end prototype.

That means:

- It already shows the app design and user experience.
- It does not have a real backend yet.
- Most of the content is mock data inside `app.js`.
- It can be hosted online right now as a demo site.
- To make it a real product, someone will still need to connect login, database, jobs, messages, profiles, and media to a backend.

## 2. What is inside the folder

Main files:

- `index.html` = the main page
- `app.js` = the app logic and mock content
- `styles.css` = custom styling
- `config.js` = Tailwind config for styling
- `Images/` = local images used by the prototype
- `netlify.toml` = deployment settings for Netlify
- `IndstryPrototype.tsx` = React version of the concept that can be moved into a React app later

## 3. First step after receiving the ZIP

1. Save the ZIP file to the computer.
2. Unzip it.
3. Open the unzipped folder.
4. Make sure you can see files like `index.html`, `app.js`, and the `Images` folder.

## 4. Easiest way to preview the app

If they just want to look at the prototype quickly:

1. Open the folder.
2. Double click `index.html`.
3. The app should open in a browser.

Important:

- This is fine for a quick preview.
- For real editing, testing, and hosting, it is better to use GitHub and an IDE.

## 5. Put the project on GitHub

GitHub is useful because it keeps a backup, tracks changes, and makes hosting easier.

### Option A: easiest method using the GitHub website

1. Create a GitHub account if needed.
2. Log in to GitHub.
3. Click `New repository`.
4. Name it something like `indstry-prototype`.
5. Keep it `Private` if the project should not be public.
6. Click `Create repository`.
7. Click `uploading an existing file`.
8. Drag the full unzipped project folder contents into GitHub.
9. Wait for upload to finish.
10. Click `Commit changes`.

Important:

- Upload the files inside the folder, not the ZIP file itself.
- Make sure the `Images` folder uploads too.

### Option B: use GitHub Desktop

If they prefer a simpler app experience:

1. Install GitHub Desktop.
2. Sign in.
3. Choose `Add an Existing Repository from your Hard Drive` if the folder is already a git repo.
4. If needed, choose `Create a Repository` from the folder.
5. Publish it to GitHub.

## 6. Best IDE to continue work

Recommended IDE: **VS Code**

Why:

- Free
- Easy to use
- Good for HTML, CSS, JavaScript, and React
- Huge plugin library
- Works well with GitHub

### Setup in VS Code

1. Install [VS Code](https://code.visualstudio.com/).
2. Open VS Code.
3. Click `File` then `Open Folder`.
4. Select the unzipped `INDSTRY_Prototype_Pack` folder.
5. Install these helpful extensions:

- `Live Server`
- `Prettier`
- `ESLint`
- `GitHub Pull Requests and Issues` if they plan to work with GitHub a lot

### How to run it in VS Code

1. Open the project folder in VS Code.
2. Right click `index.html`.
3. Click `Open with Live Server`.
4. The app should open in the browser.

If Live Server is not available:

1. Install the `Live Server` extension first.
2. Then try again.

## 7. Good online IDE option

If they do not want to install software, use **Replit**.

Why:

- Runs in the browser
- Good for simple prototypes
- Easy to share

Basic path:

1. Create a Replit account.
2. Create a new HTML/CSS/JS project.
3. Upload the project files.
4. Run or preview the project in the browser.

This is good for light editing. For bigger product work, VS Code is the better long term choice.

## 8. Best way to host the current prototype

Recommended host: **Netlify**

Why:

- This project already includes a `netlify.toml` file.
- Netlify works very well for static front end projects.
- It is simple for non technical users.
- It can redeploy automatically when GitHub changes.

### How to host on Netlify

1. Create a [Netlify](https://www.netlify.com/) account.
2. Log in.
3. Click `Add new site`.
4. Choose `Import an existing project`.
5. Connect GitHub.
6. Select the GitHub repository for this project.
7. Netlify should detect the settings automatically.
8. If it asks for a publish directory, use `.`.
9. If it asks for a build command, use `echo 'No build step needed'`.
10. Click `Deploy site`.

After deploy:

1. Netlify will give a live URL.
2. Open the URL to confirm the app loads.
3. Rename the site if needed to something cleaner.

## 9. Other hosting option

GitHub Pages can host simple static sites too, but Netlify is better for this project because:

- It already has Netlify config
- Redirects are easier
- Future backend friendly setup is easier

If they insist on GitHub Pages, it can work for the current front end demo, but Netlify is the cleaner option.

## 10. Very important note about backend

Right now, this project is **not connected to a real backend**.

So even if the site is hosted online:

- log in is not real yet
- jobs are mock data
- messages are mock data
- profiles are mock data
- course content is mock data
- bookings are mock data

The app looks real, but the data is still hard coded in `app.js`.

## 11. Where the mock data currently lives

In `app.js`, there are sections like:

- `mockFeed`
- `mockJobs`
- `mockBrandLaunches`
- `mockRecentCircle`
- `mockMessages`

This means the app is currently reading local sample data instead of talking to a backend.

## 12. How to connect a real backend later

Recommended backend for this project: **Supabase**

Why Supabase:

- Easier for startups and prototypes
- Has database, auth, file storage, and APIs
- Good for social apps, jobs, messaging, and profiles
- Works well with JavaScript and React

### Core backend pieces needed

To make INDSTRY real, these systems will need to be built:

1. User accounts
2. Login and sign up
3. User profiles
4. Jobs database
5. Feed posts database
6. Messaging system
7. Media storage for images and videos
8. Course or learning content storage
9. Booking or hiring workflow

### Suggested Supabase tables

Basic first version:

1. `users`
2. `profiles`
3. `posts`
4. `jobs`
5. `messages`
6. `conversations`
7. `courses`
8. `bookings`
9. `saved_posts`
10. `saved_jobs`

### Basic backend setup path

1. Create a Supabase project.
2. Create the database tables.
3. Turn on authentication.
4. Create storage buckets for images and video.
5. Add API calls from the front end to Supabase.
6. Replace mock data in `app.js` with real database reads.
7. Add forms for creating posts, applying to jobs, and sending messages.
8. Test all user flows.

## 13. Best development path if they want to keep building the product

The current hosted demo is fine for presentation.

For real product development, the best path is:

1. Keep this version online as a visual prototype.
2. Move the app into a proper React project.
3. Use the included `IndstryPrototype.tsx` as the starting UI.
4. Add routing, components, and state management.
5. Connect Supabase or another backend.
6. Slowly replace mock data with live data.

Recommended stack for the next real build:

1. Front end: React or Next.js
2. Styling: Tailwind CSS
3. Backend: Supabase
4. Hosting: Vercel or Netlify
5. Code editor: VS Code

## 14. Clean step by step path for the next person

If the next person is taking over, this is the easiest order to follow:

1. Unzip the folder.
2. Open `index.html` and make sure the prototype loads.
3. Upload the project to GitHub.
4. Open the project in VS Code.
5. Run it with Live Server.
6. Deploy it to Netlify so there is a live demo link.
7. Review `app.js` to understand the mock data.
8. Decide whether to keep editing this static version or move to React.
9. If building the real app, use `IndstryPrototype.tsx` in a React app.
10. Choose and set up a backend such as Supabase.
11. Replace mock data one section at a time.

## 15. Simple warning to include in the email

You can copy this message:

> This ZIP contains the front end prototype for INDSTRY. It is ready to preview and host as a demo site, but it is not connected to a live backend yet. The main visual prototype runs from `index.html`, `app.js`, and `styles.css`. The next step is to upload it to GitHub, open it in VS Code, deploy it to Netlify, and then connect a backend like Supabase if you want to turn it into a real working product.

## 16. Short version for a very non technical person

If they only need the shortest possible version:

1. Unzip the folder.
2. Upload the files to GitHub.
3. Open the folder in VS Code.
4. Use Live Server to preview it.
5. Connect GitHub to Netlify to put it online.
6. Remember that the app is only a front end demo right now.
7. To make it real, connect a backend like Supabase.

## 17. Final recommendation

If someone is taking this over, the simplest and safest route is:

1. Use VS Code
2. Store the project on GitHub
3. Host the current demo on Netlify
4. Rebuild or continue the real app in React
5. Use Supabase for backend, auth, and storage

That gives them a clear path from prototype to working product.
