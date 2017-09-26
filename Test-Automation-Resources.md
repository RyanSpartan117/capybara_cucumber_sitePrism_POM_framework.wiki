
* [A 10 hour course on Ruby](https://www.codecademy.com/learn/learn-ruby) - programming language used at Three in the test automation suite. Crucial for the implementation.
* [Martin Fowlers brief description on the Given/When/Then structure](https://martinfowler.com/bliki/GivenWhenThen.html) - Part of BDD.
* [Cucumber is the software tool](http://www.engineyard.com/blog/cucumber-introduction) - The tool we use to write the code in a BDD fashion.  
* We follow the Page Object Model(POM) Design Pattern. Used to section the code into getting the elements you want to click on or check from the website, and the test scripts that involve those elements.   
![Page Object Model](https://raw.githubusercontent.com/pluralsight/guides/master/images/2a2a896f-44af-4954-820a-ba3efc485970.png)  

* After all of the above and going through the example below, the best thing to do next would be an example project. Which I can put together if there's any interest.

#### An example test from our test suite:  

The feature(Given/When/Then):  

```
Feature: Support landing page links and functionality
	Scenario: Searching for a support issue
		Given I am on the Support page
		When I type "how can I top up" into the search bar
		Then I should see "how can I top up" in the predicted list
		And I should see "top-up" in the first search result
```  

The Step Definition(Where the test scripts are written):  

```
Given(/^I am on the Support page$/) do
  @three_website = Threewebsite.new
  @three_website.support_page.load
  expire_cookies
  @three_website.pop_ups.wait_for_footer
  @three_website.pop_ups.closeFeedbackPopUp
  @three_website.support_page.assertTitle
end
```  

And the two page objects that it uses with the relevant methods:  

``` 
class Pages::Supportpage < SitePrism::Page

	set_url "www.Three.co.uk/Support"
	set_url_matcher /Support/

	def assertTitle
		expect(findPageName).to eql("three:Support.")

end
```

```
class Pages::Popups < SitePrism::Page

  def closeCookies
    if(find(:id, "rwd-cookie-message").visible?)
      puts "found the cookie banner"
      click_link('close cookie banner')
      puts "killed the cookie banner"
    end
    rescue
  end
  
  def closeFeedbackPopUp
    # puts "looking for foresee popup"
    if(find(:xpath, "//*[@id=\"acsMainInvite\"]/a", wait: 3).visible?)
      puts "found the foresee popup"
      find(:xpath, "//*[@id=\"acsMainInvite\"]/div/a[1]").click
      puts "killed the foresee popup"
    end
    rescue
    ## puts "no foresee popup found"
  end

```

The method names should always be written to make it obvious what that method achieves: `def closeFeedbackPopUp` closes the Feedback popup on the Three website.  

As always, i'm always available if you have any questions or would like to see anything

Ryan