# Northstar Studio — Static Website

A fictional creative-studio website for practicing a GitHub → Jenkins → Docker deployment workflow.

## Files

- `index.html` — page structure and content
- `style.css` — responsive layout and styling
- `script.js` — mobile navigation and dynamic footer year
- `assets/mark.svg` — locally stored brand mark
- `Dockerfile` — builds an Ubuntu + Apache web-server image

## Run locally with Docker

Build the image:

```bash
docker build -t northstar-website .
```

Run the container:

```bash
docker run -d --name northstar-site -p 8080:80 northstar-website
```

Open `http://localhost:8080`.

Stop and remove the container:

```bash
docker rm -f northstar-site
```

## Practice change

Edit a heading or paragraph in `index.html`, commit and push the change to GitHub. Your Jenkins job can then build a new image and replace the running container.

This is a fictional demo brand. The site uses locally stored assets and does not require an external image download.
