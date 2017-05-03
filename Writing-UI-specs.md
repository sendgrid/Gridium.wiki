# Rules of thumb

## Avoid using webdriver in a spec
good
```
#switch accounts
AccountPage.logout
LoginPage.visit.login
```

bad
```
Driver.delete_all_cookies
Driver.refresh
Driver.visit login_url
```

## Avoid using selectors in a spec

good
```
details = AccountPage.get_account_details
expect(details).to include account_name
```

bad
```
Page.find(:xpath, "//tr/following-sibling::td/div[contains(@class, 'account-details')"]).click
expect(Page).to have_xpath "//tr/following-sibling::td/td[text()='#{account_name}']"
```