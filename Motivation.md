# Motivation

## Flask loose structure

I guess we can agree when thinking that structure a Flask application can easily become an overthinking problem. It's understandable while we think that Flask is better suited for micro services and we must expose not a lot of endpoints and these endpoints should go "straight to the point", so structure is not a big worry. However, when you think about a complete application, with a login system, views handlers and templates, sub-systems inside the main app, all that awesome freeness is not much suitable now. You need to think about a consistent structure, because your app can (and it will) grow and you must lay down a firm foundation. For this intention, Flask provides Blueprints, however it doesn't propose a "right" way to use. And this is expected. As we use Flask we see it tries to be not opinionated.

## No batteries included

Ok, I guess the first thing you will say is "If you want batteries included, go to Django". I could perfectly agree. However, if Django is a little bit too much for my project? Or if my team is way more familiar to Flask than Django? And when we say "Flask or Django" we are choosing between the ORM and templating system as well.
Anyway, that is not the only question. Everytime I need a new model, or q new class for views o a new blueprint there's a lot of manual work and copy and paste to do. While this is error prone it's also counterproductive. What if we have a way to automate part of this repetitive work?

## Here comes Flask Highway

Flask Highway proposes to solve these problems. Defining a default and solid structure to your application and use this to expose a CLI to create the files you need in the right place, providing shortcuts for accelerate your application development.
With the base app you have a structure easy to maintain and scale. With the CLI you have an interface to create the parts you need, like new blueprints, new models and views.

Browse the wikipages to discover how to speed your development.