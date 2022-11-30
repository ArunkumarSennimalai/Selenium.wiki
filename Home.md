package newproject;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
//comment the above line and uncomment below line to use Chrome
//import org.openqa.selenium.chrome.ChromeDriver;
public class PG1 {


    public static void main(String[] args) {
        // declaration and instantiation of objects/variables
    	System.setProperty("webdriver.gecko.driver","C:\\geckodriver.exe");
		WebDriver driver = new FirefoxDriver();
		//comment the above 2 lines and uncomment below 2 lines to use Chrome
		//System.setProperty("webdriver.chrome.driver","G:\\chromedriver.exe");
		//WebDriver driver = new ChromeDriver();
    	
        String baseUrl = "http://demo.guru99.com/test/newtours/";
        String expectedTitle = "Welcome: Mercury Tours";
        String actualTitle = "";

        // launch Fire fox and direct it to the Base URL
        driver.get(baseUrl);

        // get the actual value of the title
        actualTitle = driver.getTitle();

        /*
         * compare the actual title of the page with the expected one and print
         * the result as "Passed" or "Failed"
         */
        if (actualTitle.contentEquals(expectedTitle)){
            System.out.println("Test Passed!");
        } else {
            System.out.println("Test Failed");
        }
       
        //close Fire fox
        driver.close();
       
    }

}


[About](https://www.selenium.dev/#)
[Downloads](https://www.selenium.dev/downloads)
[Documentation](https://www.selenium.dev/documentation)
[Projects](https://www.selenium.dev/projects)
[Support](https://www.selenium.dev/support)
[Blog](https://www.selenium.dev/blog)
[English](https://www.selenium.dev/#)
Selenium automates browsers. That's it!
What you do with that power is entirely up to you.

Primarily it is for automating web applications for testing purposes, but is certainly not limited to just that.

Boring web-based administration tasks can (and should) also be automated as well.

Selenium Conference Chicago 2023
The next SeleniumConf will be an in-person event in Chicago, March 28-30, 2023. 
×
Getting Started
Selenium WebDriver
If you want to create robust, browser-based regression automation suites and tests, scale and distribute scripts across many environments, then you want to use Selenium WebDriver, a collection of language specific bindings to drive a browser - the way it is meant to be driven.

[READ MORE](https://www.selenium.dev/documentation/webdriver/)
Selenium IDE
If you want to create quick bug reproduction scripts, create scripts to aid in automation-aided exploratory testing, then you want to use Selenium IDE; a Chrome, Firefox and Edge add-on that will do simple record-and-playback of interactions with the browser.

[READ MORE](https://selenium.dev/selenium-ide/)
Selenium Grid
If you want to scale by distributing and running tests on several machines and manage multiple environments from a central point, making it easy to run the tests against a vast combination of browsers/OS, then you want to use Selenium Grid.

[READ MORE](https://www.selenium.dev/documentation/grid/)
Selenium Level Sponsors
BrowserStack
Sauce Labs
Experitest
Applitools
Perfecto
LambdaTest
Subject7
Avo Automation
News
BELLATRIX Test Automation Framework for C# and JAVA
Wednesday, November 16, 2022

By Anton Angelov ([@angelovstanton](https://www.linkedin.com/in/angelovstanton/))

Customize and extend BELLATRIX, a cross-platform .NET 6 and JAVA test automation framework to perfectly fit your needs. Start on top of hundreds of best practices features and integrations.

[Read More ](https://www.selenium.dev/blog/2022/bellatrix-test-automation-framework/)
Introducing Selenium Manager
Friday, November 04, 2022

By Boni García ([@boni_gg](https://twitter.com/boni_gg))

Get a working environment to run Selenium out of the box with a new beta feature!

[Read More ](https://www.selenium.dev/blog/2022/introducing-selenium-manager/)
Selenium 4.6.0 Released!
Friday, November 04, 2022

By Diego Molina ([@diegofmolina](https://twitter.com/diegofmolina))

Today we’re happy to announce that Selenium 4.6.0 has been released!

[Read More ](https://www.selenium.dev/blog/2022/selenium-4-6-0-released/)
[MORE NEWS](https://www.selenium.dev/blog)
Support the Selenium Project
Want to support the Selenium project? Learn more or view the full list of sponsors.

[LEARN MORE](https://www.selenium.dev/sponsors)
Donate to Selenium
with PayPal
PayPal - The safer, easier way to pay online! PayPal
© 2022 Software Freedom Conservancy All Rights Reserved
[About Selenium](https://www.selenium.dev/about/)
