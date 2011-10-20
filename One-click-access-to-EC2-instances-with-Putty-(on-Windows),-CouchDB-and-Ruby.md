I use a windows machine at work, so I use Putty to access all of my fun Linux goodies up in the cloud.  I have several EC2 EBS based instances that I'm continually stopping and starting for various reasons (mostly to save money though).
However, my Putty workflow was a royal pain. Every restart of an instance required waiting for it to boot, finding out its new public address, and then load that address into Putty to connect. After I strained my pinky after too much ctrl-C/ctrl-V, I decided to find a way to automate the process.  Google to the rescue!! or so I thought. I couldn't find anything that solved my problem out of the box on Google, probably due to my (lack of good) Google-fu, but I was left to my own devices, and so by finding little hints and clues from various places I finally created a simple one-click login work flow.

## Do the two step
It seemed pretty simple, I just need to do a couple of things.
* Get the updated public address for the restarted instance
* Somehow get that address as a parameter to Putty

##Who am I
Well for this to work at all I needed a way to get the instance address.  What I wanted was to be able to use a meaningful name to me (Like: WebServer) as the handle and have all the details go on behind the scenes.

RatHole #1: ec2-api tools. I won't bore you with my floundering, but I didn't find an elegant way to do what I wanted.  Not only that, I wasn't really keen on having an ec2-api dependence. I didn't use them in my normal, cumbersome workflow, why include them now if I didn't have to. It didn't help that it's heavily dependent upon the local environment.

Luckily a (Stack Overflow)[http://stackoverflow.com/questions/7525702/how-to-find-the-ip-address-of-an-amazon-ec2-instance-on-reboot] question provided an alternate way. From within an instance you can use:

    http://instance-data/latest/meta-data/public-ipv4

to query the instance metadata for its public IP.

curl -s http://instance-data/latest/meta-data/public-ipv4




