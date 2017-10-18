Our company requires a tool to manage our logistics.
The current situation where we do everything by hand is unbearable.
We write everything on paper: into calendars, on sheets that we collect in folders, then we give these folders to the drivers in the morning after we have loaded the trucks.
We need some tool in which our logisticians in our office have an overview of the pending orders.
The logisticians should be able to prepare tours without having to run around with paper all the time, but do it with a few clicks on the screen.
The drivers should then see their tours for the next few days on their mobiles.
We want to manage the same workload with less logisticians, the system should automatically assemble some tours.
Maybe the system could also track single deliveries instead of whole tours, because sometimes our customers reject our deliveries or they are not available when our truck arrives.
If the driver could mark the deliveries as successful and unsuccessful while on tour, this would give the logisticians a head start to reschedule the delivery for another day.
Some tours take longer than expected, we should be able to monitor how much we were off with our estimation, so that we can investigate the odd ones out.

To create a basic skeleton for your application, you can refer to [this guide](Setting-Up-a-Spring-MVC-JPA-Project).

## Milestones

### Penne

This is the first release where you should concentrate on building a simple but usable core that focusses only on the basic features.
This does not have to be pretty, but it should serve as a base that you can show your customer to discuss further extensions.

Tag name: v0.1.0
Submission deadline: 24‑Oct‑17 @ 23:45

### Sugo

This is what makes the taste:
In this phase you should implement specialized solutions for special needs.
At the end of this phase you should have a product that may still not win beauty contests, but it should be a reliable work horse.

Tag name: v0.2.0
Submission deadline: 21‑Nov‑17 @ 23:45

### Parmigiano

This is the phase where you should smoothen all the edges and maybe add another unique selling point for your product.
The devil is in the detail.
Come up with an entertaining presentation, you may be able to convince other customers to buy your product.

Tag name: v0.3.0
Submission deadline: 12‑Dec‑17 @ 23:45

## Tagging

To submit a milestone, tag it with the tag name and push it to your GitHub repository.
Make sure that the tag is actually usable by checking it out and importing it as a fresh project.
This fresh project should build and run.
You can do it like this on the command line:

```
# create & push to remote
git tag v0.1.0
git push --tags

# list (local)
git tag

# checkout
git checkout v0.1.0

# help
git tag --help
```

You may also want to look at the git [documentation](https://git-scm.com/book/en/v2/Git-Basics-Tagging).