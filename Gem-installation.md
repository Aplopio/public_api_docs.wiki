On Mac OSX (Mavericks/Yosemite) install following before `bundle install`:


```bash
gem uninstall libv8
brew install v8
gem install therubyracer
gem install libv8 -v '3.16.14.3' -- --with-system-v8
```

[Reference](http://stackoverflow.com/questions/24081473/how-to-install-therubyracer-gem-on-10-10-yosemite)