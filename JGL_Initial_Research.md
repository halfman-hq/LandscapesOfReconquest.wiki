1. [State of JS roundup on Front End Components](https://2018.stateofjs.com/front-end-frameworks/conclusion/). Vue.js and React come out on top.
1. [Initial AR A-Frame project from Autonome](https://github.com/autonome/aframe-ar), years old now, with Geolocation disabled.
1. [ngokevin's React for A-Frame](https://github.com/ngokevin/aframe-react), he says he wouldn't recommend using it as React isn't performant in the way that VR/AR needs to be, as well as the wrong metaphor for A-Frames Entity Component System (ECS).
1. [A-Frame XR](https://github.com/mozilla/aframe-xr) Mozilla's version of A-Frame with AR capabilities.
1. [Halo labs thinking on using A-Frame XR](https://blog.halolabs.io/our-journey-from-a-vr-to-an-xr-editor-ada40305fa9) but this is being built for their [product](https://www.halolabs.io/). [More intial thoughts from them](https://blog.halolabs.io/building-ar-vr-with-javascript-and-html-97af4434bcf6). Jim - [they look like they've shutdown - but maybe they'll open source everything?](https://blog.halolabs.io/halo-labs-is-closing-heres-why-bbadaa10dfe)
1. [Geolocation API documentation from Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).
1. Doing a search for geolocation, gps or location on the [A-Frame NPMjs component list](https://www.npmjs.com/search?q=aframe-component&page=1&ranking=optimal) yields no results, so going through manually. A list of possibly useful things are below:
    1. [aframe-dialog-popup-component](https://github.com/editvr/aframe-dialog-popup-componen): Provides a component that constructs a toggle-able dialog with a title, description, image, and close button.
    1. [ngokevin's k-frame layout component](https://ngokevin.github.io/kframe/components/layout/): Position and layout child entities in 3D space for A-Frame.
1. Going through the [A-Frame blog](https://aframe.io/blog/) for useful components and projects yields the following results (searched back to [week 64](https://aframe.io/blog/awoa-64/)):
    1. [Presentation about vue.js integration with a-frame](https://slides.com/stowball/intro-to-webxr/#/46)
    1. [Loading data from json](https://jgbarah.github.io/aframe-playground/data-04/)
    1. [Presentation about developing in XR](https://www.youtube.com/watch?v=WWFbqhtrF0E)
    1. [Component to record Gifs](https://github.com/ngokevin/kframe/tree/master/components/camera-recorder) (useful for documentation and media).
    1. [triggering events based on location of viewer's phone relative to the origin](https://twitter.com/acwervo/status/941212685043081216)
    1. [Demo of transitioning between different sounds in AR](https://twitter.com/acwervo/status/935041498491396096)
    1. [Demo of ar.js marker generation (backup if we can't get GPS functioning)](https://aframe.io/blog/arjs/)
1. Watching [Casper Fabricius (Cimmerse): Building WebXR Applications in Practice](https://www.youtube.com/watch?v=WWFbqhtrF0E). Some notes:
    1. A-Frame works well for static content - which is what we are doing. As js runs in a single thread on the browser. If you have to load things as you go, then you get lots of frame skips. Could do this on a web worker, but it's hacky.
    1. They first used a-frame-ar / three.ar.js (from Google). Only works in special browsers that aren't on app stores.
    1. Then Mozilla released XR viewer, which uses a-frame-xr and three.xr.js (from Mozilla). So they converted to that. Works on [https://muuce.com/](https://muuce.com/)
    1. They teamed with Geenee to do image recognition in the browser, but again only in XR viewer.
    1. Talks about the problem of only having access to the camera within Mobile Safari.
    1. Talks about the problem of getting a user to download an app.
    1. AR on mobile - XR viewer on iOS and coming on Android in Chrome. Meta and Hololens on Windows. But all in beta.
1. Should we build this in pure [three.xr.js](https://github.com/mozilla/three.xr.js) or in [aframe-xr](https://github.com/mozilla/aframe-xr)? A-Frame has lots of components and the like, but three.xr.js seems closer to pure js.
1. Got this nugget from the A-Frame Slack:

utopiah [Oct 16th at 10:18 AM]
@blairmacintyre are aframe-xr and webxr-ios still active projects? I assume ARKit 2 from iOS 12 brings improvements but I'm wonder when it might become available on those platforms

blairmacintyre [1 month ago]
We are still using them, and I’m working on updates.

blairmacintyre [1 month ago]
However, my goal is to release a version of the WebXR Viewer that has a newer webxr.js embedded in it (see initial version at https://github.com/mozilla-mobile/webxr-ios-js ) that conforms to WebXR Device API.
mozilla-mobile/webxr-ios-js

blairmacintyre [1 month ago]
The intent is that three.xr and aframe-xr go away:  once three and aframe support webxr, there’s no need for them.

blairmacintyre [1 month ago]
EXCEPT, there are some basic components in these systems that should be refactored out, since they will be useful on top of AFrame in AR.

utopiah [1 month ago]
ok thanks for the clarification including on the expected transition path