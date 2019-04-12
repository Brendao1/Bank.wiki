- Difficulties:
- Tests for the table that is outputted to the console
- Indentation of the table in the tests
- Getting Code Climate to track test coverage with SimpleCov
- Bundler version for running Rubocop
- Travis.yml configuration
- GitHub reporting the repo as being CSS. Used git rm --cached to ignore the coverage folder, this fixed the issue because the coverage files include a lot of HTML and css:
```
git rm -r --cached .
git add .
git commit -m "Clean up ignored files"
```

- Outstanding: 
     - get Code Climate working for SimpleCov
     - get test coverage badge 
     - mock and stub class dependencies in the tests
