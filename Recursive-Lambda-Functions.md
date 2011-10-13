I ran into a case where I wanted a recursive lambda. And a google search led me to Nathan Weizenbaum's [blog](http://nex-3.com/) post on [Fun with the Y Combinator](http://nex-3.com/posts/43-fun-with-the-y-combinator-in-ruby). He has an excellent write up of this problem in general. However, since I always seem to need to refresh my brain on how to think about recursion, there were bits of his post that I struggled to fully comprehend, namely this wonderful line of code known as the self-application function:

     lambda{|f| f.call(f)}

Or in non-anonymous method form

block/yield version

    def self_app &f
      yield f
    end

Or with a block as a formal parameter to a named method

    def self_app(f)
      f.call(f)
    end

So what does it do?  Well first notice that f must be a function, since we're going to be calling it.  Second, notice that this function must accept a parameter, and that parameter will be the very same function.  Let's create a function, g

    g = lambda{"Hello Lambda World"}

Can we pass this function to the self-application function?  No, because it's not accepting the parameter the self application function (f) is passing to it.  Let's fix that.

    g = lambda{|me| "Hello Lambda World from #{me.inspect}"}

and apply the self-app function (and label that function as f).

    f = lambda{|f| f.call(f)}
    
    f.call(g)
    #=> "Hello Lambda World from #<Proc:0xb2ddd8@(irb):5 (lambda)>" 

So the Hello World function  g can be referenced from the Hello World function g ... sounds pretty close to recursion.

Let's make a super simple recursive function to test things out:

    sr = lambda do |n, m=0|
      return m if n==0
      sr.call(n-1, m += n)
    end

This function just sums up all the numbers from 0 to n by taking n, adding it to m (which is initially 0), subtracting 1 from n and then adding that to m (which is now n), repeating again so m = n + (n-1) + (n-2), and so on until n reaches 0.
For example:

    sr.call(5)
    #=> 15

So let's try it:

    f.call(sr).call(5)

and fail with

    undefined method `-' for #<Proc:0xb2d1f0@scratch.rb:70 (lambda)> (NoMethodError)

Our recursive function sr got passed as a parameter, and we tried to subtract one from it and raised an exception. Hmm, let's think this through.  The self-app function is getting passed the recursive lambda (`sr`), and calling `sr` with `sr` ... aha! the recursive function is being passed itself as the first parameter, not the number `5` as we want.
But how do we pass parameters when only the function is being passed in? We could accept `sr` as a parameter. Hmmm, maybe call it `this` since `self` is a keyword.  Now things are beginning to feel a bit familiar. Let's see where we are:

    f.call(sr).call( lambda{|this| ... do something with this ... })  # this should be the sr function

So taking it a step further

    f.call(sr).call( lambda{|this| this.call(5)})

But that fails as well with the same error. So let's follow the flow again: Theself-app function `f` is called with `sr` with `sr` as a parameter. Oh! See the problem? We've no handle in `sr` for `sr`, we need to send the wrapper lambda to `f` so that `this` can be set to `sr`:

    wr = lambda{|this| this.call(sr).call(5)}

    f.call(wr).call( wr )

Still not working, we get that pesky proc instead of n. Why? Because `wr` is the `this`, not `sr` like we want. If `wr` is now `this` is there a way to call `sr` from within `wr`?  Well if `{|f| f.call(f)}` worked once, maybe it will work again with `{|this| this.call(this)}` which we could pass `sr` to to get a handle on `sr` like so:

    {|this| this.call(this)}.call(sr).call(5)


Let's look at `sr` again.

    sr = lambda do |n, m=0|
      return m if n==0
      sr.call(n-1, m += n)
    end
    wr = lambda{|this| this.call(


    




