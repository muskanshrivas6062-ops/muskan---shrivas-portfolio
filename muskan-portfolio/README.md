# Muskan Shrivas — Portfolio Website

A responsive personal portfolio made with HTML, CSS and vanilla JavaScript.

## Run locally
1. Extract `Muskan_Shrivas_Portfolio.zip`.
2. Open the extracted `muskan-portfolio` folder in VS Code.
3. Open `index.html` in a browser, or use the VS Code Live Server extension.

## Add your photo later
- Put your image inside the `assets` folder (for example `profile-photo.jpg`).
- In `index.html`, replace the initials card inside `.hero-art` with an image element, e.g.
  `<img class="profile-photo" src="assets/profile-photo.jpg" alt="Muskan Shrivas">`
- Add suitable styling for `.profile-photo` in `style.css`.

## Add your resume later
- Save your resume as `resume.pdf` inside the `assets` folder.
- In `index.html`, replace the `Resume can be added later` note with:
  `<a class="button secondary" href="assets/resume.pdf" download>Download Resume</a>`

## Contact form
The contact form opens the visitor's default email application using a `mailto:` link. It does not store messages on a server. For a hosted form that submits without opening an email app, connect a form service or backend.

## Notes
- Certificate images and the AWS Academy PDF supplied for this portfolio are in `assets/`.
- The diabetes research entry is described as conference-presented, without naming a conference or claiming publication.
- Update any project details or dates if you want to make them more specific.
