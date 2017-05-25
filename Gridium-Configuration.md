# [Gridium Configuration](https://github.com/sendgrid/Gridium/blob/master/lib/gridium.rb)
In the spec helper gridium can be configured with various properties. This is the page to explain in detail how to use them.
1. [browser](#browser)
1. [browser_source](#browser_source)
1. [target_environment](#target_environment)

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
1. install node.js and phantomjs
```
brew install node
npm install -g phantomjs-prebuilt
```
2. Modify gridium configuration `config.browser = :phantomjs`

## browser_source
Use these two settings for running tests using a local browser or remote browser

```
Gridium.configure do |config|
  config.browser_source = 
  config.target_environment = 
end
```

### :local
This will use a browser installed on the machine that's running the test; your laptop

```
browser_source = :local
```

### :remote
This will use a browser installed on a node on the selenium grid
```
browser_source = :remote
```

## target_environment
This is the URL to the selenium grid's hub and will only have an effect when `browser_source = :remote`
This will allow tests to send work to browsers that are on nodes on the grid.
```
Gridium.configure do |config|
  config.target_environment = "http://hub:4444/wd/hub"
end
```

## screenshot_on_failure
This toggles on the taking of screenshots when using certain log levels.
```
Gridium.configure do |config|
  config.screenshot_on_failure = 
end
```

### true
This will enable all `Log.warn` and `Log.error` messages to also take a screenshot.
```
config.screenshot_on_failure = true
```
They will be named in this format: `screenshot_yyyy_mm_dd__hh_mm_ss__log_level.png`

eg: screenshot__2017_05_25__11_08_46__error.png

## TODO: the rest of the properties
