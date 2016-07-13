This is documentation for some basic designs. It includes features, workflows and APIs.

## Features

- See only images from Twitter lists
- Like, then archive

## Workflows

- Initially login with Twitter ID
- Choose list to show (personal, or any other's): e.g. `/noraesae/lovelive`
- Show a list
  - images with uploader, retweeter
  - buttons to like and link
  - hidden tweet ids
- Like to archive
  - archive: save images and information(id, images, uploader, retweeter, link)

## APIs

- `/auth/twitter`
  - `GET` to login

- `/session` Twitter session login/logout
  - `GET` to check current session
  - `DELETE` to logout

- `/twitter/lists`
  - `GET` to get my lists

- `/twitter/lists/:owner/:slug`
  - `GET` to get image tweets in a list
    - `?from=:statusId`
    - `?to=:statusId`

- `/twitter/like`
  - `POST` to like and archive a tweet
  - `{ owner, slug, statusId }`

- `/archives`
  - `GET` to get a list of archives

- `/archives/:owner/:slug`
  - `GET` to get archived images, in the same format with `/twitter/lists/:name`