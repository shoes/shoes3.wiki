### A Note about Lion

We're still shaking out 10.7 support. Bug reports very welcome! [We've got a bug tracker thread](https://github.com/shoes/shoes/issues/125) about it already.

## Building

Here's what you have to do to build shoes:

1) make sure you have [homebrew](https://github.com/mxcl/homebrew/wiki) and git installed. And a Ruby, 1.9.2 seems fine.
2) `git clone https://github.com/shoes/shoes.git`
3) `cd shoes`
4) `rake osx:deps:install`
5) `rake`

Aaaand you should end up with a .app!