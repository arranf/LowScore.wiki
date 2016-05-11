# A Quick Note on Libraries
[This blog post](http://www.sureshjoshi.com/mobile/4-rules-to-picking-android-libraries/) is a fantastic overview of the state of Android libraries. In summary there are *tons* out there, many are untested and not useful, and so it comes down to a few largely used helpful ones. We use quite a few of them and I imagine we'll use many of the others listed in that post eventually.

# The Libraries
## [Retrofit](http://square.github.io/retrofit/) (v2)
A networking library, used for all of our REST requests. Find the endpoint classes in `networking` and the objects that are returned in `model`.
Would recommend the tutorials [here by the author of the library](https://inthecheesefactory.com/blog/retrofit-2.0/en) and [here by FutureStudio](https://futurestud.io/blog/retrofit-getting-started-and-android-client)

## [Picasso](http://square.github.io/picasso/)
Used to load images asynchronously and also populate images in notifications. 
Would recommend the link in the heading for basic examples and usage but [Futurestudio's series](https://futurestud.io/blog/picasso-getting-started-simple-loading) if you need more examples.

## [ButterKnife](http://jakewharton.github.io/butterknife/)
Used annotations reduce the amount of repetitive code and keep things sane. `@Onclick` for onclick handlers rather than anonymous classes. `@BindView(R.id.text)` rather than findViewById(R.id.text)`. Helps keeps things organised!

## [GSON](https://github.com/google/gson)
GSON is used to parse JSON into Objects, it should be fairly self explanatory but if you see @ annotations in objects such as @Expose or @Serialize then this is why. I don't understand many of its ins and outs but it is well supported.

## [Couchbase Lite](https://github.com/couchbase/couchbase-lite-android)
Used to store all of our data locally. Hurrah for persistence! Github in the header link which branches to a few places. Here's a handy link to the [useful bit of the developer docs](http://developer.couchbase.com/documentation/mobile/1.2/develop/training/build-first-android-app/starter-code-android/index.html).