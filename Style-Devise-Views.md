Here are instructions on how to style Sign In, Sign Up, Forgot Password, etc when Devise is used for authentication.

1. Create new Preseason app
  
  ```
  gem install preseason
  preseason my-new-app
  What db will you be using? [postgres, mysql, sqlite] postgres
  What is your postgres database username? (leave blank for `whoami`)
  What is your postgres database password? (leave blank for none)
  Will you be using Factory Girl? [y/n] n
  Will you be using Authlogic? [y/n] n
  Will you be using ActiveAdmin? [y/n] n
  Ok then, how about Devise? [y/n] y
  Will this app be deployed to Heroku? [y/n] n
  Will this app need to support Internet Explorer 8 (install selectivizr.js and respond.js)? [y/n] n
  ```

2. Run database migrations
  
  ```
  rake db:create
  rake db:migrate
  ```

3. Create Devise views
  
  ```
  rails generate devise:views
  ```

4. Visit Devise pages
  
  ```
  rails server
  http://lvh.me:3000/users/sign_in
  http://lvh.me:3000/users/sign_up
  http://lvh.me:3000/users/password/new
  ```

5. Style associated file markup (if needed)
  
  ```
  app/views/devise/sessions/new.html.erb
  app/views/devise/registrations/new.html.erb
  app/views/devise/passwords/new.html.erb
  ```
6. Add styling to `app/assets/stylesheets`
7. If there isn't currently a Rails repo for this project, feel free to create a new repo and commit this. 
8. Congrats. You've made the back end developer's life easier.