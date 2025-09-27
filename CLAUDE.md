# Members Only Rails App - The Odin Project

## Project Overview
A Rails application that implements a "members-only" secret posting system where users can create posts, but only signed-in users can see who wrote each post.

## Requirements

### Basic Setup
- Users with standard authentication attributes (name, email, password)
- Users can create posts
- Use Devise for authentication
- Update README as needed

### Data Models Needed
- **User model** (via Devise)
  - Standard Devise attributes (email, password)
  - Additional: name
- **Post model**
  - Content/body field
  - Foreign key to User (author)
  - Timestamps

### Authentication and Posts Features

#### Post Management
- Posts controller with routes for `[:new, :create, :index]` only
- Before action to restrict `#new` and `#create` to signed-in users only
- No editing or deleting posts functionality needed

#### Views and Logic
- **New Post Form** (`app/views/posts/new.html.erb`)
  - Form to create new posts
  - Auto-populate author (user_id) based on signed-in user
  - Redirect to index on successful creation

- **Posts Index** (`app/views/posts/index.html.erb`)
  - Show list of all posts
  - Display author names ONLY if user is signed in
  - Hide author names for anonymous/signed-out users

#### Expected Behavior
- Signed-out users: See posts but no author names
- Signed-in users: See posts with author names visible
- Only signed-in users can create new posts

## Testing Scenarios
1. Create posts while signed in
2. Sign out and verify author names are hidden on index
3. Sign back in and verify author names reappear
4. Verify anonymous users cannot access new/create post actions

## Key Security Feature
The "secret" is that post authorship is only visible to authenticated members of the community.