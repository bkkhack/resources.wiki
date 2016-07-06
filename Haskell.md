#### [Learn You a Haskell for Great Good!](http://learnyouahaskell.com/)

A popular whimsical book available on the web for free, often suggested as the first place to start for learning Haskell.

#### [Write Yourself a Scheme](https://en.wikibooks.org/wiki/Write_Yourself_a_Scheme_in_48_Hours)

Many Haskell tutorials are more like guided tours of the language's features Write Yourself a Scheme is all about practice. If you need to get your hands dirty with Haskell this will help out.

#### [Real World Haskell](http://book.realworldhaskell.org/) from O'Reilly

Although it is becoming dated, this is still a frequently-referenced resource thoroughly covering Haskell fundamentals.

#### University of Pennsylvania CIS 194

The lecture notes and assignments make a good supplement to Learn You a Haskell, since it follows a similar curriculum. Brent Yorgey's material has been popular in the community and is also available on [School of Haskell](https://www.schoolofhaskell.com/school/starting-with-haskell/introduction-to-haskell). The Brisbane Functional Programming Group has [recorded some talk videos](https://github.com/bfpg/cis194-yorgey-lectures) that follow the 2013 lecture notes.

  - [Spring 2013](http://www.seas.upenn.edu/~cis194/spring13/) by instructor Brent Yorgey.
  - [Spring 2015](http://www.seas.upenn.edu/~cis194/) by instructor Noam Zilberstein, covers some material different from 2013 in the later part of the course.

#### [edX - Introduction to Functional Programming] (https://www.edx.org/course/introduction-functional-programming-delftx-fp101x-0)

This course is designed to give a comprehensive introduction to functional programming using Haskell as the primary language. The lectures are fun and of just the right length with good exercise questions. The programming assignments are quite easy but are good enough to get the theoretical concepts through to the student. Overall, a good course for someone who has some experience in programming but knows nothing about functional programming or Haskell.

#### [What I Wish I Knew When Learning Haskell](http://dev.stephendiehl.com/hask/)

This has grown to cover a huge amount of ground, from language and concepts to tools. A good place to check for short, terse reference information.

#### [Exercism](http://exercism.io/languages/haskell)

If you've learned the basic language syntax, try some hands-on Haskell coding exercises. Exercism presents problems to solve with failing tests, urging to write code to get the tests passing. This is similar to the style of [koans], but with an added (optional) element of online peer review.

[koans]: http://www.lauradhamilton.com/learn-a-new-programming-language-today-with-koans

#### Set Up and Build Haskell Projects

This is a brief getting started guide—you can find more detailed ones from other resources, but this should get you going within a few minutes at a hack night.

If you're just starting Haskell development for the first time, I recommend you start with the [Stack] tool set. Stack is a build tool and dependency manager that will install the Haskell compiler (GHC) for you automatically if needed, so it's the only thing you need to install. Another popular choice is the [Haskell Platform], which includes the [Cabal] build system tooling, comparable to `maven`, `pip`, `gem`, `npm`, `composer`, etc. if you're familiar with those tools for other languages. Stack builds upon Cabal and has similar commands, but it emphasizes using the [Stackage] repository for stable sets of package releases, among some other extra features. You may have a smoother experience using Stack, but you will likely find more guides showing `cabal` usage since it is older and more of a community standard to-date. The choice is up to you.

Stack is steadily gaining adoption, [now featured as on option on the official haskell.org site](https://www.haskell.org/downloads). You can [read more about how Stack aims to improve the Haskell tooling experience](https://www.fpcomplete.com/blog/2015/06/why-is-stack-not-cabal).

Install your choice of the tools according to the links above, or check your OS package manager—for Homebrew on OS X for instance, you can `brew install haskell-stack`, or `brew tap caskroom/cask` followed by `brew cask install haskell-platform`.

Once you've installed one of the toolsets, starting and building projects will look like this:

##### With Stack

    $ stack new helloworld
    $ cd helloworld
    $ stack setup  # Installs Haskell compiler (GHC) if needed.
    $ stack build
    $ stack exec helloworld-exe

Stack uses sandbox-like project isolation functionality by default, so you don't encounter version conflicts for dependencies used across multiple Haskell projects.

For more, read [the full Stack user guide](http://docs.haskellstack.org/en/stable/GUIDE.html), or try [a comprehensive video tutorial](https://www.youtube.com/watch?v=sRonIB8ZStw) if you like learning by video.

##### With Cabal (Haskell Platform)

    $ mkdir helloworld && cd helloworld
    $ cabal update  # First time: refresh cabal's index of the latest library packages
    $ cabal init    # Interactively prompts you to set up a new project.
                    # Choose an executable project, rather than library.
    $ echo 'main = putStrLn "Hello, world!"' > Main.hs
    $ cabal run

Cabal supports "sandboxes" which isolate dependencies for each project that you work on, like virtualenv for Python, `node_modules` local to the project for `npm`, etc. This is strongly recommended to avoid "dependency hell" situations. Just run `cabal sandbox init` and Cabal will then use the project-specific sandbox. `cabal freeze` creates a `cabal.config` config file with explicit dependency versions which you can check into version control for a team.

For more, read [the Cabal guides][Cabal] or [What I Wish I Knew When Learning Haskell](http://dev.stephendiehl.com/hask/#cabal).


[Haskell Platform]: https://www.haskell.org/platform/
[Stack]: http://haskellstack.org/
[Cabal]: https://www.haskell.org/cabal/
[Stackage]: https://www.stackage.org/