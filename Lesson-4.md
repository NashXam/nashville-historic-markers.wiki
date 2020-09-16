---

# Storing and Retrieving Data

---
#### Housekeeping Notes:
_If you haven't had time to work through [Lesson 1](https://github.com/NashXam/nashville-historic-markers/wiki/Lesson-1) (Installing Xamarin), please follow along with someone else in class for this lesson. The Xamarin download and installation process can be lengthy._

_Because **Android** provides the smallest barrier to entry to begin writing a mobile app with Xamarin, that's where we'll focus class efforts. If you would prefer to work with iOS, feel free to work in parallel, or wait for an instructor iOS version to appear shortly after class._

---

_This time we're going to try something a little different._

The topics of storing and retrieving stored data are pretty vast. We could cover endless examples, storage techniques, patterns for accessing data, and all of the intricate details therein. 

This lesson will very simply talk about why we store data and show one example of how to do that using a SQLite database. 

> Here are some of the high-level concepts we'll talk about in this lesson:
> 
> - Why we store data
> - General approaches to storing data
> - The strategy pattern (or provider model)
> - The repository pattern

Rather than providing step-by-step instructions on building out the existing project, in this lesson we will dissect a completed example.

**Let's get started!**

---

## Why we store data

> _Placeholder for notes from class_

## General approaches to storing data

> _Placeholder for notes from class_


## The Strategy Pattern (or Provider Model)

Without getting too dogmatic, these two ideas are similar. It's the idea that we have some logic/algorithm that we want to encapsulate for "easy" swapping later on - maybe at runtime or maybe swapping class implementations later on. 

Here are the high points:

> **Strategy Pattern**
> 
> - usually interface driven
> - defines a family of algorithms
> - encapsulates each algorithm
> - makes the algorithms interchangeable within that family  
> 
> _[notes from wikipedia](https://en.wikipedia.org/wiki/Strategy_pattern)_
> 
> **Provider Model**
> 
> - usually abstract base class driven
> - allows a "component" to have multiple implementations
> - providers are typically instantiated using a factory method
> 
> _[notes from wikipedia](https://en.wikipedia.org/wiki/Provider_model)_

In our case, we need some mechanism for storing and retrieving data. We define a contract for storing and retrieving that data with _**IMarkerStorageProvider**_, then implement that contract using a SQLite database in _**SQLiteProvider**_. 

We could very easily also satisfy the contract with a NoSql database like _Akavache_ or _Couchbase Lite_. We could even use a cloud storage framework like _Parse_. In these cases, we would create new classes that implement the _**IMarkerStorageProvider**_ interface. They might be called something like  _**AkavacheProvider**_, _**CouchbaseLiteProvider**_, or _**ParseProvider**_.

I'm using the Provider nomenclature because I feel like it is more descriptive in this case, but the code uses interfaces instead of abstract classes.

## The Repository Pattern

I like how [this MSDN article](https://msdn.microsoft.com/en-us/library/ff649690.aspx) articulates the repository pattern.

Some high-points of the article:

> Objectives:
> 
> - You want to maximize the amount of code that can be tested with automation and to isolate the data layer to support unit testing.
> - You access the data source from many locations and want to apply centrally managed, consistent access rules and logic.
> - You want to implement and centralize a caching strategy for the data source.
> - You want to improve the code's maintainability and readability by separating business logic from data or service access logic.

The descriptions of these patterns start sounding mostly the same after a while don't they? :)

The basic notion of the repository pattern is that rather than referencing our SQLite database code directly, we provide a layer of abstraction that knows how to talk to the storage mechanism and translate the data back. 

Our example is relatively simple. However, as an exercise we're using the repository pattern _**and**_ the strategy pattern together to make sure that we can easily swap out how we handle storage anytime. 

In fact, we could extend the **MarkerRepository** from this lesson to accept multiple storage providers. Maybe we want to store data locally, but then store the data in the cloud as well. We could do that without much work by adding a new **IMarkerStorageProvider** implementation and making sure that the **MarkerRepository** forwards calls to each implementation.

Maybe something like this:

   ``` csharp
   private readonly List<IMarkerStorageProvider> storageProviders;
   public MarkerRepository(List<IMarkerStorageProvider> storageProviders) 
   {
	   this.storageProviders = storageProviders;
   }

   public async Task SaveMarkerAsync(Marker marker)
   {
      foreach(var provider in storageProviders)
      {
         await provider.SaveMarkerAsync(marker);
      }
   }
   ```

---

## Dissecting the completed lesson

Let's break down what changed in the app.

#### New components & packages
In order to store data in a SQLite database, we needed to pull in a library - whether via the Xamarin component store or via Nuget. I chose Nuget because there was a PCL version of the SQLite.Net ORM that also supported _async/await_.

- added `SQLite.Net-PCL` via Nuget 
- added `SQLite.Net.Async-PCL` via Nuget

#### SQLite
[SQLite](https://www.sqlite.org/) is a lightweight, yet powerful SQL database that can run on a lot of platforms. Specifically, it is great for mobile data storage because of its efficiency and cross-platform nature.

We want to continue our progress in trying to share as much code as possible in our PCL. A challenge that we have when using SQLite is that the implementation specifics are very platform specific. 

To work around that restriction, the `HistoriCrawl.PCL > Data > ISQLite` interface was created. `ISQLite` will stand in for platform-specific implementations which we will build & define in the client app.

> `ISQLite` helps guide the building of a platform-specific implementation of a SQLite database

`HistoriCrawl.Droid > SQLite.cs` is the Android implementation of `ISQLite`. 

> The Android implementation of `ISQLite` allows us to target Android-specific storage locations

#### SQLite Provider
As mentioned above while talking about the **Strategy Pattern**, we're using an approach to plug our SQLite database access into the app in such a way that we could replace the SQLite provider with any other provider later on.

- **`IMarkerStorageProvider`** is an interface that outlines methods for storing Marker data 
- **`SQLiteProvider`** is a SQLite implementation of `IMarkerStorageProvider` that uses a SQLite database as its backing store

#### Marker Repository
As mentioned above while talking about the **Repository Pattern**, we're using an approach to access our `Marker` data in such a way that how and where we're storing that data is invisible to the consumer of the repository. 

Among other things, this level of abstraction and encapsulation allows us to store and retrieve data without caring how it is implemented. This is great by itself, but is especially beneficial for unit testing.

> **`MarkerRepository`** grants access to Marker data without knowing/caring about how the data is stored

#### SharedApp Helper
In order to help us easily access the `MarkerRepository` and load new data from our Android application without having to provide explicit implementations, we've created a static helper class called **`SharedApp`** in the `HistoriCrawl.PCL` project. 

There are a lot of ways to accomplish this type of thing, but a simple static class gets the job done simply.

#### Editing + Saving Marker Attributes
One of the last changes that was made to the app can be found both in the `HistoriCrawl.Droid` project.

**`MainActivity`**

- changed how the app is initialized with data
- changed how the list of markers is populated
- changed how we pass data to the `MarkerActivity`
- completely reset stored/edited `Marker` data by tapping the **Reset** button

**`MarkerAdapter`**

- changed how the list appears / changes as fields are edited

**`MarkerActivity`**

- changed how we load marker data on the page
- added "tap to edit" functionality to the title, description, and location of a marker
- editing an attribute then tapping the Save button saves the value to disk
- the edited value will be reflected on the `MainActivity` screen when you return


---

## Try this at home
As a class take-away, try building in functionality that allows you to edit a **Marker**, and associate an image with the record. Store the image locally so that anytime you review the marker, it will show up in the marker image placeholder area instead of the Xamarin logo. It'd be great if you could change the image again later.

> Hints:
> 
> - Possible to store data as byte array in SQLite database
> - Need to use a [Google](https://developer.xamarin.com/guides/android/getting_started/installation/configure_emulator/) or [Genymotion](https://www.genymotion.com/#!/) emulator that supports emulating photo capture. The Xamarin Android Player doesn't support image capture yet.

Try some things at home, and let's talk about them next time!