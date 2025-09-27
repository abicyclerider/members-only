# Members Only - Rails App

A Rails application implementing a "members-only" secret posting system where users can create posts, but only signed-in users can see who wrote each post.

## Features

- User authentication with Devise
- Post creation restricted to signed-in users
- Anonymous users can see posts but not their authors
- Signed-in users can see post authors (the "secret")

## Setup

1. Clone the repository
2. Run `bundle install` to install gems
3. Run `rails db:migrate` to set up the database
4. Start the server with `rails server`
5. Visit `http://localhost:3000`

## Usage

- **Anonymous users**: Can view all posts but author names are hidden
- **Signed-in users**: Can view posts with author names and create new posts
- Sign up/Sign in links are available on the homepage

## Models

- **User**: Authentication via Devise, has name, email, password
- **Post**: Contains content, belongs to a User

This project was built as part of The Odin Project curriculum.
