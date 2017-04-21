# [Gridium Configuration](https://github.com/sendgrid/Gridium/blob/master/lib/gridium.rb)
In the spec helper gridium can be configured with various properties. This is the page to explain in detail how to use them.

## browser
Use the browser setting to choose which browser to run tests with like so:
```
Gridium.configure do |config|
  config.browser = 
end
```

### :chrome
1. Visit https://sites.google.com/a/chromium.org/chromedriver/downloads
2. Download chromedriver
3. unzip and make findable on $PATH
```
cd ~/Downloads
unzip chromedriver_mac64.zip 
cp ./chromedriver /usr/local/bin
```
4. Modify gridium configuration `config.browser = :chrome`
### :firefox
1. Visit https://github.com/mozilla/geckodriver/releases
2. Download geckodriver
3. unzip and make findable on $PATH
```
cd ~/Downloads
tar zxf ./geckodriver-v0.15.0-macos.tar.gz 
cp ./geckodriver /usr/local/bin
```
4. Modify gridium configuration `config.browser = :firefox`
### :phantomjs
1. Visit https://github.com/mozilla/geckodriver/releases
2. Download geckodriver
3. unzip and make findable on $PATH
```
brew install node
npm install -g phantomjs-prebuilt
```
4. Modify gridium configuration `config.browser = :phantomjs`

## TODO: the rest of the properties
