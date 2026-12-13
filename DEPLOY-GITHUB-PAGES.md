# Put GuideTour India online with GitHub Pages (free)

You do not need to write code. About 10 minutes.

## What you need
- The folder `guidetour-india` from this download (or the zip file).
- A free account at github.com.

## Step 1: Create your account
1. Go to **github.com** and click **Sign up**.
2. Verify your email.

## Step 2: Create a repository (a folder online)
1. Click the **+** at the top right, then **New repository**.
2. Name it `guidetour-india` (small letters, no spaces).
3. Choose **Public**. (Free GitHub Pages needs Public.)
4. Tick **Add a README file** only if you like. It is fine either way.
5. Click **Create repository**.

## Step 3: Upload the files
1. In your repository click **Add file**, then **Upload files**.
2. Open the unzipped `guidetour-india` folder on your computer.
3. Drag in **index.html** and **robots.txt** and the **data** folder.
   - If dragging the folder doesn't work, upload the two files first, then upload the contents of `data` in a second round. `index.html` is the one that matters.
4. Scroll down and click **Commit changes**.

Important: the file must be named exactly **index.html**, in the main level of the repository (not inside another folder).

## Step 4: Turn on GitHub Pages
1. Click **Settings** (top menu of your repository).
2. Click **Pages** in the left menu.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Under **Branch**, choose **main** and folder **/ (root)**, then click **Save**.
5. Wait 1 to 3 minutes and refresh the page. A banner shows your link:
   `https://YOUR-USERNAME.github.io/guidetour-india/`

## Step 5: Test it (5 minutes)
1. Open your link on your phone and on a computer.
2. **Map:** the home page map should show India with markers. Tap a marker and then **Open guide**.
3. **Search:** type `taj` (opens Agra), `kerala` (shows a list) and `xyz` (shows "No match" with a Find on OpenStreetMap button).
4. **Location:** tap **Use My Location** and allow it. Then open a destination and tap **Get road distance**.
5. **Start place:** type `Guntur` in the starting-place box and tap **Find**.
6. **Photos:** open Jaipur, Goa and Hampi. A photo and a "From Wikipedia" line should appear after a second.
7. **Plane:** tap **Get Directions**. The plane animation plays, then Google Maps opens.
8. **Languages and voice:** choose Telugu, then tap the microphone and the Listen button.

## If something looks wrong

| Problem | What to do |
|---|---|
| Page not found (404) | Check the file is named `index.html` at the top level. Wait 3 minutes. |
| Old version still showing | Refresh hard (Ctrl+Shift+R, or clear the browser cache on your phone). |
| Map is grey or blank | Check your internet. Wait a moment. If a note says tiles could not load, the map service is blocked on that network. |
| Location does nothing | Allow location for the site in your browser settings. It only works on `https://` links. |
| Photos missing | Wikipedia may be slow or blocked. The coloured banner is the fallback. |

## Updating the website later
1. Ask Claude for the change and download the new `index.html`.
2. In your repository click **Add file**, then **Upload files**.
3. Drag the new `index.html` in. It replaces the old one.
4. Click **Commit changes**. The site updates in 1 to 3 minutes.

## Safety rules
- Never put passwords, payment gateway secret keys or API secrets in these files. The repository is public.
- Do not enter your bank details anywhere in this project.

## Custom domain (later)
When you buy a domain, go to **Settings, then Pages, then Custom domain** and follow GitHub's DNS instructions. HTTPS is added free.
