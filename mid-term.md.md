#  RUBY 
### What is Ruby ?
Ruby is an interpreted, high-level, general-purpose programming language which supports multiple programming paradigms. It was designed with an emphasis on programming productivity and simplicity. In Ruby, everything is an object, including primitive data types. It was developed in the mid-1990s by Yukihiro "Matz" Matsumoto in Japan.
### Ruby's Overview
#### What is Ruby used for?

* Web development

Ruby on Rails gives web developers everything they need to build a web application. Rails uses conventions that define the structure of every Rails app, so developers can spend less time configuring their projects. It has code generators that will generate parts of your application with a simple command, so developers write less code.

* Static site generation

A static site generator still uses code, but it generates all the pages for a website at one time. Those pages are then deployed to a server, and when you visit a URL, you are served a static HTML file. Web sites built with static site generators are fast, efficient, secure, and easy to deploy. They're also useful for sites where content doesn't change frequently.

* DevOps and automation

Ruby is widely used for DevOps, automation, and website deployment. Heroku is a popular web app deployment platform that makes launching apps quick and easy, even for users who are unfamiliar with DevOps. Startups flocked to Heroku when it was first introduced because it allowed small teams to test, deploy, and stage their applications without a dedicated DevOps engineer. Now Heroku supports multiple languages, but originally it only supported Ruby.

Vagrant is a tool for managing virtual machines from command line. It allows developers to code and run projects developed for a specific operating system run on any operating system. For example, a developer can build services made to run on Linux on their Mac or Windows laptop and be sure that it will run correctly when deployed. Vagrant is written in Ruby, and Vagrant development environments must be configured with Ruby.

Chef and Puppet are tools that DevOps engineers use to automate and manage the configuration of web applications and servers. Using Chef or Puppet, engineers can define application environments with a simple configuration file and then use that configuration to launch instances of the application without any manual steps on any platform.

* Web servers

You can also use Ruby to build web servers. Passenger, Unicorn, and Puma are web servers written in Ruby. They process raw incoming HTTP requests, send them to correct backend web applications, and then handle the HTTP response sent back from the application. Ruby web application servers work hand in hand with web development frameworks written in Ruby.

* Data processing

Ruby is also a great language for data processing, cleaning, and filtering. Ruby's built-in map, reduce, and select functions are powerful tools used to solve many data processing problems.

* Web scraping and crawling

Ruby has a wide variety of packages available that make extracting data from web pages a breeze. Ruby libraries like Vessel are used to crawl and download web pages. Nokogiri, another popular Ruby library, is then used to parse the HTML from the pages that have been crawled to extract specific parts of the page in a structured way to make it useable for data analysis.

### Features of Ruby
* Open-source and freely available on the Web, but it is subject to a license.
* General-purpose is to interpreted programming language.
* Case-sensitive language. Lowercase letters and uppercase letters are different.
* Flexible language as you can easily remove, redefine or add existing parts to it. It allows its users to freely alter its parts as they wish. 
* Dynamic programming language because Ruby programs are not compiled. All class, module and method definition are built by the code when it run , any variable can hold any type of object. When a method is called on an object, Ruby only looks up at the name irrespective of the type of object. This is duck typing. It allows you to make classes that pretend to be other classes. 
If an already initialized constant will be modified in a script, it will simply trigger a warning but will not halt your program.
* Object oriented programming language. Each and every value is an object. Every object has a class and every class has a super class. Every code has their properties and actions. Ruby is influenced with Smalltalk language. Rules applying to objects applies to the entire Ruby.
* Feature of single inheritance only. Ruby has classes as well as modules. A module has methods but no instances. Instead, a module can be mixed into a class, which adds the method of that module to the class. It is similar to inheritance but much more flexible.
* Ruby generally prefers English keyword and some punctuation is used to decorate Ruby. It doesn't need variable declaration.
* Server-side scripting language similar to Python and PERL.
* Can be used to write Common Gateway Interface (CGI) scripts , can be embedded into Hypertext Markup Language (HTML) , developing Internet and intranet applications.
* Ruby has a clean and easy syntax that allows a new developer to learn very quickly and easily.
* Scalable and big programs written in Ruby are easily maintainable.
* Ruby can be installed in Windows and POSIX environments , can easily be connected to DB2, MySQL, Oracle, and Sybase and support many GUI tools such as Tcl/Tk, GTK, and OpenGL.
* Ruby has a rich set of built-in functions, which can be used directly into Ruby scripts.
* Ruby defines some naming conventions for its variable, method, constant and class 
Constant: Starts with a capital letter.
Global variable: Starts with a dollar sign ($).
Instance variable: Starts with a (@) sign.
Class variable: Starts with a (@@) sign.
Method name: Allowed to start with a capital letter.
* Ruby methods can also be defined using keyword arguments.Methods are allowed to end with question mark (?) or exclamation mark (!). By convention, methods that answer questions end with question mark and methods that indicate that method can change the state of the object end with exclamation mark. Ruby singleton methods are per-object methods. They are only available on the object you defined it on.
If a method is lost, Ruby calls the method_missing method with name of the lost method.
* Multiple statements in a single line must contain semi colon in between but not at the end of a line.
* In Ruby there are approximately 42 keywords which can't be used for other purposes. They are called reserved words.

### Ruby's Syntax
The syntax of the Ruby programming language is broadly similar to that of Perl and Python , class and method definitions are signaled by keywords, whereas code blocks can be defined by either keywords or braces.Ruby keeps all of its instance variables completely private to the class and only exposes them through accessor methods (attr_writer, attr_reader, etc.). Ruby can be created with a single line of code via metaprogramming.

Ruby's design forces all instance variables to be private, but also provides a simple way to declare set and get methods. This is in keeping with the idea that in Ruby one never directly accesses the internal members of a class from outside the class; rather, one passes a message to the class and receives a response.

## EXAMPLES :

```ruby
puts "This is main Ruby Program"

END {
   puts "Terminating Ruby Program"
}
BEGIN {
   puts "Initializing Ruby Program"
}
```
Result :

![image](https://user-images.githubusercontent.com/79677946/173887246-01f1da82-0489-4167-ab5c-fdd10fef1c4f.png)

![image](https://user-images.githubusercontent.com/79677946/173887604-3e5a573a-32b1-4fd0-9893-f6b8b87ec9cc.png)

```
array = [1, 'hi', 3.14]
array.each {|item| puts item }
# prints:
# 1
# 'hi'
# 3.14

array.each_index {|index| puts "#{index}: #{array[index]}" }
# prints:
# 0: 1
# 1: 'hi'
# 2: 3.14

# The following uses a (a..b) Range
(3..6).each {|num| puts num }
# prints:
# 3
# 4
# 5
# 6

# The following uses a (a...b) Range
(3...6).each {|num| puts num }
# prints:
# 3
# 4
# 5
```
![Screenshot 2022-06-16 020218](https://user-images.githubusercontent.com/79677946/173894908-4d7802ef-e8e3-402e-939f-7a822a067f19.png)


References:

https://www.codecademy.com/resources/blog/what-is-ruby-used-for/

https://en.wikipedia.org/wiki/Ruby_(programming_language)#Syntax

https://www.tutorialspoint.com/ruby/index.htm

https://www.javatpoint.com/ruby-features
