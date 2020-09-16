# Lists Continued / REST-based Web Services

---
#### Housekeeping Notes:
_If you haven't had time to work through [Lesson 1](https://github.com/NashXam/nashville-historic-markers/wiki/Lesson-1) (Installing Xamarin), please follow along with someone else in class for this lesson. The Xamarin download and installation process can be lengthy._

_Because **Android** provides the smallest barrier to entry to begin writing a mobile app with Xamarin, that's where we'll focus class efforts. If you would prefer to work with iOS, feel free to work in parallel, or wait for an instructor iOS version to appear shortly after class._

---

In this lesson, we'll start where the last lesson left off with the list of historical markers. 

1. In section 1, we'll add **Master-Detail** behavior to the existing list.
2. In section 2, we'll remove our static list data, and start pulling historical marker data from the **web service** provided by [data.nashville.gov](https://data.nashville.gov/).

In case we aren't able to complete everything outlined in the lesson, an instructor will post completed examples that will be available for download before the next lesson.

## From Last Time
Let's start where the last lesson left off. 

Please **download** the [completed Lesson 2 project](https://github.com/NashXam/nashville-historic-markers/releases/tag/v0.2) or continue working with your own project from last time.

1. Open Xamarin Studio _(or Visual Studio)_
2. From the menu bar, choose **File > Open...**
3. Browse to the **HistoriCrawl.sln** solution. Tap the _Open_ button.


## Test the Emulator
Before we get too far, let's make sure that the emulator works, and review the working application.

1. Launch Xamarin Android Player (or equivalent)
2. Start one of the installed devices
3. Wait for the device to start up. 
4. Unlock the device by swiping the **lock** symbol.
4. Choose the opened emulator from the device dropdown list in Xamarin Studio
5. Tap the **> _(Play)_** button to deploy the application to the emulator

Make sure that the application launches and that you see a list of historical markers.

---

## Section 1: Master-Detail List Behavior
Simply put, **Master-Detail** is an interface design pattern for displaying a **Master** list of abbreviated information, then, providing a way to view **Detail** information for each item in the master list.

The **Master** list of historic markers was created in the last lesson. From here, instead of displaying an alert box after tapping a historic marker, the app will navigate to a **Detail** page. This page will show more detailed information about the Historic Marker that was tapped.

First, create a new page **Layout** and **Activity**.

1. Create a Marker page layout
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Droid > Resources > layout** folder. Select **Add > New File**
   2. Choose **Android > Layout**
   3. Name it **MarkerPage**. Tap the _New_ button.
   4. Open **HistoriCrawl.Droid > Resources > layout > MarkerPage.axml** in _Source_ view
   5. Replace with this code block
   
	   ``` xml
		<?xml version="1.0" encoding="utf-8"?>
		<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
		    android:layout_width="match_parent"
		    android:layout_height="match_parent">
		    <RelativeLayout
		        android:layout_width="match_parent"
		        android:layout_height="match_parent">
		        <ImageView
		            android:id="@+id/marker_image"
		            android:layout_width="wrap_content"
		            android:layout_height="200dp"
		            android:layout_marginBottom="20dp"
		            android:layout_alignParentTop="true"
		            android:layout_alignParentLeft="true"
		            android:layout_alignParentRight="true"
		            android:background="#ffffff"
		            android:scaleType="centerInside"
		            android:src="@drawable/icon" />
		        <TextView
		            android:id="@+id/marker_title"
		            android:layout_width="wrap_content"
		            android:layout_height="wrap_content"
		            android:paddingLeft="16dp"
		            android:paddingRight="16dp"
		            android:paddingBottom="20dp"
		            android:layout_below="@id/marker_image"
		            android:textSize="20sp" />
		        <TextView
		            android:id="@+id/marker_description"
		            android:layout_width="wrap_content"
		            android:layout_height="wrap_content"
		            android:paddingLeft="16dp"
		            android:paddingRight="16dp"
		            android:paddingBottom="20dp"
		            android:layout_below="@id/marker_title"
		            android:textSize="14sp" />
		        <TextView
		            android:id="@+id/marker_location"
		            android:layout_width="wrap_content"
		            android:layout_height="wrap_content"
		            android:paddingLeft="16dp"
		            android:paddingRight="16dp"
		            android:paddingBottom="20dp"
		            android:layout_below="@id/marker_description"
		            android:textSize="14sp" />
		        <TextView
		            android:id="@+id/marker_latitude"
		            android:layout_width="wrap_content"
		            android:layout_height="wrap_content"
		            android:paddingLeft="16dp"
		            android:paddingBottom="20dp"
		            android:layout_below="@id/marker_location"
		            android:textSize="14sp" />
		        <TextView
		            android:id="@+id/marker_longitude"
		            android:layout_width="wrap_content"
		            android:layout_height="wrap_content"
		            android:paddingLeft="16dp"
		            android:paddingRight="16dp"
		            android:paddingBottom="20dp"
		            android:layout_below="@id/marker_location"
		            android:layout_toRightOf="@id/marker_latitude"
		            android:textSize="14sp" />
		    </RelativeLayout>
		</ScrollView>
	   ```
   
   
2. Create a Marker Activity
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Droid** Project. Select **Add > New File**
   2. Choose **Android > Activity**
   3. Name it **MarkerActivity**. Tap the _New_ button.
   4. Open **HistoriCrawl.Droid > MarkerActivity.cs**
   5. Replace with this code block
	   
	   ``` csharp
	   using System;
		using Android.App;
		using Android.OS;
		using Android.Widget;
		using HistoriCrawl.Portable;
		
		namespace HistoriCrawl.Droid
		{
			[Activity(Label = "Marker", Icon = "@drawable/icon")]
			public class MarkerActivity : Activity
			{		
				protected override async void OnCreate(Bundle bundle)
				{
					base.OnCreate(bundle);
					SetContentView(Resource.Layout.MarkerPage);
		
					var title = FindViewById<TextView>(Resource.Id.marker_title);
					var description = FindViewById<TextView>(Resource.Id.marker_description);
					var location = FindViewById<TextView>(Resource.Id.marker_location);
					var latitude = FindViewById<TextView>(Resource.Id.marker_latitude);
					var longitude = FindViewById<TextView>(Resource.Id.marker_longitude);
				}
			}
		}
	   ```

Now, a page exists that should be able to display detail information about a historic marker. 

The next challenge will be to navigate to the Marker detail page after tapping a marker and to show the correct marker's detail information.

1. Enable navigation to the **MarkerActivity**
   1. Open **HistoriCrawl.Droid > MainActivity.cs**
   2. Replace the body of the `OnItemClick` method with the following

	   ``` csharp
		void OnItemClick(object sender, AdapterView.ItemClickEventArgs e)
		{
			var intent = new Intent(this, typeof(MarkerActivity));
			intent.PutExtra("marker_position", e.Position);
			StartActivity(intent);
			return;
		}
	   ```
	   
	   \* _Resolve the **Intent** namespace with `using Android.Content`_
	   
	   This sends the integer `marker_position` of the row that was tapped in an intent bundle to the intended page (_MarkerActivity_).

2. Ensure that the **MarkerActivity** displays the correct marker details
   1. Open **HistoriCrawl.Droid > MarkerActivity.cs**
   2. Alter the `OnCreate` method as follows to capture the correct marker position

      ``` csharp
		base.OnCreate(bundle);
		SetContentView(Resource.Layout.MarkerPage);
		
		// Get marker position
		var position = this.Intent.GetIntExtra("marker_position", -1);
		var marker = MarkerData.Markers[position];
      ```
	3. Add the following to the end of the `OnCreate` method to set the `Text` property on the page's controls

	   ``` csharp
		title.Text = marker.Title;
		description.Text = marker.MarkerText;
		location.Text = marker.Location;
		latitude.Text = marker.Latitude;
		longitude.Text = marker.Longitude;
	   ```

## Test the Master-Detail List Behavior
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

If everything is working so far, when a marker row is tapped, the Marker page should appear with lots of details about the Historical Marker. Great!

Tap the emulator hardware **Back** button to return to the list of markers.

---

## Section 2: Consume a REST-based Web Service
The topic of RESTful (REpresentational State Transfer) (as opposed to SOAP and/or WSDL) web services is pretty broad. We couldn't begin to scratch the surface of the topic here. 

For the purposes of this lesson, a REST-based web service is a web service that very simply transmits data based on simple HTTP methods (verbs). [[1]](https://en.wikipedia.org/wiki/Representational_state_transfer)

In this portion of the lesson, we will create a REST client in our application that will connect to the [data.nashville.gov](https://data.nashville.gov/) API to `GET` historic marker data.




## Add References to Http.Net and Json.NET
In order to share maximum amounts of code, it makes sense to put as much as possible in the **PCL**. One of the shortcomings of the PCL is that, depending on the PCL Profile that is chosen, some namespaces aren't readily available. In this case, we should put our REST client in the PCL, but `System.Http.Net` needs to be explicitly added via **NuGet** as a package. 

1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable > Packages** folder. Tap **Add Packages...**.
2. In the Add Packages window, use the search box to find _Microsoft HTTP Client Libraries_.
3. Check the checkbox next to the **Microsoft HTTP Client Libraries** package.
4. Tap the **Add Package** button.

Also, to make working with JSON easier, let's pull in the **Json.NET** package.

1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable > Packages** folder. Tap **Add Packages...**.
2. In the Add Packages window, use the search box to find _Json.NET_.
3. Check the checkbox next to the **Json.NET** package.
4. Tap the **Add Package** button.



## Create an HTTP Client
In order for the application to communicate with the API in a RESTful way, we need to construct a REST client to handle communications. 


1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable** Project. Select **Add > New File**
2. Choose **General > Empty Class**
3. Name it **RestClient**. Tap the _New_ button.
4. Open **HistoriCrawl.Portable > RestClient.cs**
5. Replace with this code block

  ``` csharp
	using System;
	using System.Net.Http;
	using System.Net.Http.Headers;
	using System.Threading.Tasks;
	using System.Collections.Generic;
	using Newtonsoft.Json;
	using System.IO;
	
	namespace HistoriCrawl.Portable
	{
		public class RestClient
		{
			private const string
			RestServiceBaseAddress = "https://data.nashville.gov/resource/vk65-u7my.json",
			AcceptHeaderApplicationJson = "application/json";
	
			public async Task<List<Marker>> GetDataAsync()
			{
				using(var client = CreateRestClient())
				{
					var getDataResponse = await client.GetAsync("", HttpCompletionOption.ResponseContentRead);
	
					// If we do not get a successful status code, then return an empty list
					if(!getDataResponse.IsSuccessStatusCode)
					{
						return new List<Marker>();
					}
	
					// Stream the response into a JSON Value object
					var responseStream = await getDataResponse.Content.ReadAsStreamAsync();
					var jsonResponse = DeserializeFromStream(responseStream);
	
					// Map JSON to model object
					var markers = JsonConvert.DeserializeObject<List<Marker>>(jsonResponse);
					return markers;
				}
			}
	
			private HttpClient CreateRestClient()
			{
				var client = new HttpClient { BaseAddress = new Uri(RestServiceBaseAddress) };
	
				client.DefaultRequestHeaders.Accept.Add(MediaTypeWithQualityHeaderValue.Parse(AcceptHeaderApplicationJson));
	
				return client;
			}
	
			private static string DeserializeFromStream(Stream stream)
			{
				var serializer = new JsonSerializer();
	
				using (var sr = new StreamReader(stream))
				using (var jsonTextReader = new JsonTextReader(sr))
				{
					return serializer.Deserialize(jsonTextReader).ToString();
				}
			}
		}
	}
  ```

Let's quickly walk through what's going on in this class.

When `GetDataAsync()` is called on the RestClient, a new HttpClient is instantiated with the Uri set to the API `GET` path. Accept headers are added to ensure that we are receiving `application/json` as a response. The code then awaits a call to `GetAsync`. For this exercise, no query parameters or filters are passed with the request. 

If an error response is received, the RestClient simply returns an empty list of `Markers`. If the response is successful, we read the stream as JSON and use **Json.NET** to deserialize the JSON into a list of markers (`List<Marker>`). The resulting list is returned to the caller.


## Update the Model
**Json.NET** is neat in that it will automatically map JSON data points to the model that we specify. For example, when we ask to return a list of Markers, **Json.NET** tries to map JSON field names to our data type's properties. It does this by simply matching strings. However, on our **Marker** data type, we have specified the marker's text as `MarkerText` -- the API returns that value as `marker_text`. We need to help **Json.NET** do its mapping by updating the **Marker** model.

1. Open **HistoriCrawl.Portable > Marker.cs**
2. Replace with this code block

   ``` csharp
	using Newtonsoft.Json;
	
	namespace HistoriCrawl.Portable
	{
		public class Marker
		{
			public long Number { get; set; }
			public string Title { get; set; }
			public string Location { get; set; }
			[JsonProperty("marker_text")]
			public string MarkerText { get; set; }
			public string Latitude { get; set; }
			public string Longitude { get; set; }
	
			public override string ToString()
			{
				return Title;
			}
		}
	}
   ```

As you can see, we have added the `JsonProperty` attribute to the `MarkerText` property. We are telling **Json.NET** to map fields with the name like **"marker_text"** to our `MarkerText` property.

## Get Data via a Marker Service
Instead of having each page new up an instance of the `RestClient` in order to get data, we can pull that logic into a service for reuse. This way, the code for `GetData` is encapsulated. We can choose to get data from somewhere else in the future without having to change several spots in code. Again, for reusability, it makes most sense to place that service in the PCL.

1. Create a **MarkerService**
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable** Project. Select **Add > New File**
   2. Choose **General > Empty Class**
   3. Name it **MarkerService**. Tap the _New_ button.
   4. Open **HistoriCrawl.Portable > MarkerService.cs**
   5. Replace with this code block

      ``` csharp
		using System.Threading.Tasks;
		using System.Collections.Generic;
		
		namespace HistoriCrawl.Portable
		{
			public class MarkerService
			{
				public async Task<List<Marker>> GetDataAsync()
				{
					var client = new RestClient();
					return await client.GetDataAsync();
				}
			}
		}
      ```
2. Introduce the **MarkerService** to **MainActivity**
   1. Open **HistoriCrawl.Droid > MainActivity.cs**
   2. Add the following private field:
   
      ``` csharp
      private readonly MarkerService markerService;
      ```
      and constructor
      
      ``` csharp
      public MainActivity()
	   {
	      this.markerService = new MarkerService();
	   }
      ```
    3. Alter the `OnCreate` method by adding the `async` keyword
    
    	``` csharp
    	protected override async void OnCreate(Bundle bundle)
    	```
    4. Alter the `OnCreate` method by replacing the current list adapter implementation

		``` csharp
		markerList.Adapter = new MarkerAdapter(this, MarkerData.Markers);
		```
		with an implementation that uses the **MarkerService**:

		``` csharp
		var markers = await markerService.GetDataAsync();
		markerList.Adapter = new MarkerAdapter(this, markers);
		```

### Quick Test
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

Tap one of the first items on your screen. Should work without any trouble. Tap the emulator hardware **Back** button to return to the list of markers.

Scroll to and tap **#50**. 

The app will crash. Know why?

**MarkerActivity** is still using the static list of markers from Lesson 2. That list only has 25 items. We need to update **MarkerActivity** to use the **MarkerService** much like we did for the **MainActivity**.

2. Introduce the **MarkerService** to **MarkerActivity**
   1. Open **HistoriCrawl.Droid > MarkerActivity.cs**
   2. Add the following private field:
   
      ``` csharp
      private readonly MarkerService markerService;
      ```
      and constructor
      
      ``` csharp
      public MarkerActivity()
	   {
	      this.markerService = new MarkerService();
	   }
      ```
    3. Alter the `OnCreate` method by adding the `async` keyword
    
    	``` csharp
    	protected override async void OnCreate(Bundle bundle)
    	```
    4. Alter the `OnCreate` method by replacing the current marker position implementation
		
		``` csharp
		var marker = MarkerData.Markers[position];
		```
		
		with an implementation that uses the **MarkerService**:

		``` csharp
		var markers = await markerService.GetDataAsync();
		var marker = markers[position];
		```
		

## Test the list using the Marker Service
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

Tapping any of the items in the **Master** list of markers should now successfully open up and display **Detail** information about the Historic Marker. 

Great job!


## Bonus Round (Finish at home)

We haven't talked about data storage yet. _Trust me -- we will (maybe even next time)._

If you observe carefully, after you tap a marker in the **Master** list, the Marker detail page appears and is empty for a brief moment. That's because the **MarkerActivity** is calling the **MarkerService** who then calls the API again to download the newest data before showing details.

Without getting too sophisticated (i.e. - without implementing a database, etc.), how might we improve this experience so that the markers are downloaded on app start, and the same records are re-used on the **MainActivity** and **MarkerActivity**?

Try some things at home, and let's talk about them next time!