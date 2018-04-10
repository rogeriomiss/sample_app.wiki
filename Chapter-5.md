# Exercises 5.1.1
1. It’s well-known that no web page is complete without a cat image. Using the command in Listing 5.4, arrange to download the kitten pic shown in Figure 5.3.8
```
>> curl -OL cdn.learnenough.com/kitten.jpg
```
2. Using the mv command, move kitten.jpg to the correct asset directory for images (Section 5.2.1).
```
>> mv kitten.jpg sample_app/app/assets/images/
```
3. Using image_tag, add kitten.jpg to the Home page, as shown in Figure 5.4.
```
<%= link_to image_tag("kitten.png", alt: "Gato logo"),
            'https://s3-us-west-2.amazonaws.com/learnenough/kitten.jpg' %>
```
# Exercises 5.1.2
1. Using code like that shown in Listing 5.10, comment out the cat image from Section 5.1.1.1. Verify using a web inspector that the HTML for the image no longer appears in the page source.
```
<%#= link_to image_tag("kitten.png", alt: "Gato logo"),
            'https://s3-us-west-2.amazonaws.com/learnenough/kitten.jpg' %>
after commented the line, does not appear in the web inspector
```
2. By adding the CSS in Listing 5.11 to custom.scss, hide all images in the application—currently just the Rails logo on the Home page). Verify with a web inspector that, although the image doesn’t appear, the HTML source is still present.
```
img {
  display: none;
}
after change in custom.scss, all images have been hidden, but appear in the web inspector
```
# Exercises 5.1.3
1. Replace the default Rails head with the call to render shown in Listing 5.18. Hint: For convenience, cut the default header rather than just deleting it.
```
changed the default call by >> <%= render 'layouts/rails_default' %>
```
2. Because we haven’t yet created the partial needed by Listing 5.18, the tests should be red. Confirm that this is the case.
```
after the tests were carried out with the call without the creation of the file rails_default.html.erb
Finished in 4.20433s
5 tests, 0 assertions, 0 failures, 5 errors, 0 skips
```
3. Create the necessary partial in the layouts directory, paste in the contents, and verify that the tests are now green again.
```
after the tests with rails_default.html.erb
Finished in 0.50657s
5 tests, 9 assertions, 0 failures, 0 errors, 0 skips
```
# Exercises 5.2.2
1. As suggested in Section 5.2.2, go through the steps to convert the footer CSS from Listing 5.17 to Listing 5.20 to SCSS by hand.
```
custom.scss CSS file conversion as suggested.
```
# Exercises 5.3.2
1. It’s possible to use a named route other than the default using the as: option. Drawing inspiration from this famous Far Side comic strip, change the route for the Help page to use helf (Listing 5.29).
```
yes, it is possible, changed the route and accessed through helf_path
```
2. Confirm that the tests are now red. Get them to green by updating the route in Listing 5.28.
```
updated test routes
Finished in 0.49238s
4 tests, 8 assertions, 0 failures, 0 errors, 0 skips

```
3. Revert the changes from these exercises using Undo.
```
Undo the changes of the exercise
```
# Exercises 5.3.3
1. Update the layout links to use the helf route from Listing 5.29.
```
updated route and link for access via helf_path
```
2. Revert the changes using Undo.
```
Undo the changes of the exercise
```
# Exercises 5.3.4
1. In the footer partial, change about_path to contact_path and verify that the tests catch the error.
```
>> rails test
# Running:

........FF

Failure:
SiteLayoutTest#test_layout_links [/home/rogerio/Documentos/DW5/workspace/sample_app/test/integration/site_layout_test.rb:10]:
Expected at least 1 element matching "a[href="/about"]", found 0..
Expected 0 to be >= 1.

```
2. It’s convenient to use the full_title helper in the tests by including the Application helper into the test helper, as shown in Listing 5.35. We can then test for the right title using code like Listing 5.36. This is brittle, though, because now any typo in the base title (such as “Ruby on Rails Tutoial”) won’t be caught by the test suite. Fix this problem by writing a direct test of the full_title helper, which involves creating a file to test the application helper and then filling in the code indicated with FILL_IN in Listing 5.37. (Listing 5.37 uses assert_equal <expected>, <actual>, which verifies that the expected result matches the actual value when compared with the == operator.)
```
.....
```
# Exercises 5.4.1
1. Per Table 5.1, change the route in Listing 5.41 to use signup_path instead of users_new_url.
```
changed the route in the test
```
2. The route in the previous exercise doesn’t yet exist, so confirm that the tests are now red. (This is intended to help us get comfortable with the red/green flow of Test Driven Development (TDD, Box 3.3); we’ll get the tests back to green in Section 5.4.2.)
```
>> test before creating the route
# Running:

..........EE

Error:
UsersControllerTest#test_should_get_new:
NameError: undefined local variable or method `signup_path' for #<UsersControllerTest:0x005636f357d160>
    test/controllers/users_controller_test.rb:6:in `block in <class:UsersControllerTest>'

```
# Exercises 5.4.2
1. If you didn’t solve the exercise in Section 5.4.1.1, change the test in Listing 5.41 to use the named route signup_path. Because of the route defined in Listing 5.43, this test should initially be green.
```
>> rails test
# Running:

............

Finished in 0.305959s, 19.6105 runs/s, 45.7578 assertions/s.

6 runs, 14 assertions, 0 failures, 0 errors, 0 skips

```
2. In order to verify the correctness of the test in the previous exercise, comment out the signup route to get to red, then uncomment to get to green.
```
>> rails test
# Running:

EE

Error:
SiteLayoutTest#test_layout_links:
ActionView::Template::Error: undefined local variable or method `signup_path' for #<#<Class:0x0055c0d10a0d60>:0x0055c0d108a2e0>
    app/views/static_pages/home.html.erb:10:in `_app_views_static_pages_home_html_erb__1359937867778929829_47143314590940'
    test/integration/site_layout_test.rb:6:in `block in <class:SiteLayoutTest>'
```
3. In the integration test from Listing 5.32, add code to visit the signup page using the get method and verify that the resulting page title is correct. Hint: Use the full_title helper as in Listing 5.36.
```
# Running:

..

Finished in 0.285727s, 3.4998 runs/s, 20.9991 assertions/s.

1 runs, 6 assertions, 0 failures, 0 errors, 0 skips

```