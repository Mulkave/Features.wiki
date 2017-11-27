```feature
Feature: Edit Profile
    In order to keep my profile up-to-date
    As a Talent
    I want to be able to modify the information in my profile

    Scenario: Edit Info
        Given I am the owner of my Talent account
        When I modify my basic information
        Then my profile info should be updated

    Scenario: Change Email
        Given I am the owner of my Talent account
        When I change my email
        Then I should receive a confirmation email
        And I should be able to login with my new credentials (email)
```
