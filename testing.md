integration testing means your test your application with all the modules plugged
so unit testing means you take out a small useful piece of functionalityand you test that in a isolated manner.

a black box testing means your test like an end user you have no idea of how the code is written how

the architecture is how the internals work how the components are organized and so on.

You test just like an end user using the application UI 

while white box testing means it is done by

the developers using source code using call data out of how the code is written they are aware of how

to load the components that are out of the internal architecture for instance 

So if we can thit right.
ng test

So let us try to get into the syntax structure of Jasmine Jasmine sin taxes are deep rooted with behavior

driven development thought process behavior driven development that is BDD is a software developmentink about that Jasmine is where we write our on unit test case and karma is is actually the runner.




Right.

So every it is a test case and all of this test case are grouped into describe so you can think about

that describe is a test suit.

So a test suit has multiple test cases.

So describe groups multiple test cases.

Right.
to run something like cleanup database or some other before each tet case we wuse before each

So basically before every it does before each will run right.

Now we also have something called us before all this before all will run once for all the test case.

Only once.So that before each actually runs for every test case for the initialization well before all just runs

once in the same way we have after each and we have after all.

some other component.

So this concept and this this fictional thing here and shows that there is a baseline on which we run

our test that is a fixed environment that has a fixed date that has a fixed context then angular component

instance runs.

OK so the first thing is we create the component instance and the next thing is we start checking using

the jasmine expects syntax
the UI connected with the angular component.

So when any change happens in the angular component it has to be replicated to the UI.

So the UI so that the UI is in sync with the component state.

So before you do any checks on the UI component you need to call the detect changes method.

This method syncs the angular component with the UI then angular components are normally running in

the normal browser.

This method is called automatically.

So during normal development we do not need to make explicit call to this method but during unit testing

we have to make explicit call the other step.