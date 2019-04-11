I was getting an error when running Rubocop that I needed Bundler2. 
My Gemfile.lock was created with Bundler 2.0.1.
What fixed it was running: 
```
gem update --system
```