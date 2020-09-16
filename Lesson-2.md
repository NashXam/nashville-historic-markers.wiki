# File > New / Working with Lists
_**Note:** If you haven't had time to work through [Lesson 1](https://github.com/NashXam/nashville-historic-markers/wiki/Lesson-1) (Installing Xamarin), please follow along with someone else in class for this lesson. The Xamarin download and installation process is lengthy._

In this lesson, we'll start from the beginning with a **File > New** solution. We'll build a list of historical markers, test our app in an Emulator, and then start building on top of our list.

In case we aren't able to complete everything outlined in the lesson, an instructor will post completed examples that will be available for download before the next lesson.

## File > New
Let's start at the beginning with a new mobile application.

_Because **Android** provides the smallest barrier to entry to begin writing a mobile app, that's where we'll focus class efforts. If you would prefer to work with iOS, feel free to work in parallel, or wait for an instructor iOS version to appear shortly after class._

1. Open Xamarin Studio _(or Visual Studio)_

2. From the menu bar, choose **File > New Solution**

3. Choose a new **Android App**. Tap the _Next_ button.

4. Configure your Android App
   - App Name: **HistoriCrawl**
   - Identifier: **com.nashxam.historicrawl**
   - Target Platforms: **Modern Development**
   - Theme: **Default**
   - Tap the _Next_ button

5. Configure the new Project
   - Project Name: **HistoriCrawl.Droid**
   - Solution Name **HistoriCrawl**
   - Tap the _Create_ button

5. Delete the **HistoriCrawl.Droid.UITests** Project

6. Delete boilerplate code
   1. Open **HistoriCrawl.Droid > MainActivity.cs**
   2. Replace with this code block:

      ``` csharp
		using Android.App;
		using Android.OS;

		namespace HistoriCrawl.Droid
		{
			[Activity(Label = "HistoriCrawl", MainLauncher = true, Icon = "@drawable/icon")]
			public class MainActivity : Activity
			{
				protected override void OnCreate(Bundle bundle)
				{
					base.OnCreate(bundle);
					SetContentView(Resource.Layout.Main);
				}
			}
		}
      ```
      
## Test the Emulator
Before we get too far, let's make sure that our emulator works.

1. Launch Xamarin Android Player (or equivalent)
2. Can you start an emulator? Which are available?
   - Download a new device with **Android 5.1.0 API 21** or greater
3. Update Android SDK if necessary
   1. From the menu bar choose **Tools > Open Android SDK Manager**
   2. Configure the **Android SDK** Tools and Platform APIs
   		- [Windows](http://developer.xamarin.com/guides/android/getting_started/installation/windows/manual_installation/#Install_Android_SDK) - _Steps 4-6_
   		- [Mac](http://developer.xamarin.com/guides/android/getting_started/installation/mac/manual_installation/#Install_Android_SDK) - _Steps 4-6_
4. Choose the opened emulator from the device dropdown list in Xamarin Studio
5. Tap the **> _(Play)_** button to deploy the application to the emulator


## Create a Project for Portable/Shared Code (PCL)
One benefit of using the Xamarin platform is the ability to write cross-platform apps while achieving a high percentage of shared code. 

One strategy for achieving a high percentage of shared code is to use a .NET _Portable Class Library (PCL)_ or _Shared Project_ for all shared code and business logic. For this project we'll focus on using a PCL, but feel free to experiment with all available options in your own project.

1. In the _Solution Explorer_, right-click the **HistoriCrawl** solution. **Add > Add New Project**

2. Choose **Other > .NET > Portable Library**. Tap the _Next_ button.

3. Configure the new Project
   - Project Name: **HistoriCrawl.Portable**
   - Solution Name: **HistoriCrawl**
   - Tap the _Create_ button

4. Delete boilerplate code
   - Right-click **HistoriCrawl.Portable > MyClass.cs**
   - **Remove/Delete**

5. Add our Model
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable** Project. **Add > New File**
   2. Choose **General > Empty Class**
   3. Name it **Marker**. Tap the _New_ button.
   4. Open **HistoriCrawl.Portable > Marker.cs**
   4. Replace with this code block:

		``` csharp
		namespace HistoriCrawl.Portable
		{
			public class Marker
			{
				public long Number { get; set; }
				public string Title { get; set; }
				public string Location { get; set; }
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
   
6. Add some Data
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Portable** Project. **Add > New File**
   2. Choose **General > Empty Class**
   3. Name it **MarkerData**. Tap the _New_ button.
   4. Open **HistoriCrawl.Portable > MarkerData.cs**
   5. Replace with this code block:

		``` csharp
		using System.Collections.Generic;

		namespace HistoriCrawl.Portable
		{
			public static class MarkerData
			{
				public static List<Marker> Markers { get; private set; }

				static MarkerData()
				{
					Markers = new List<Marker>();

					Markers.Add(new Marker {Number = 1, Title = "HEATON'S STATION", Location = "Lock No. 1 Road at end of Seminary Avenue", MarkerText = "On this bluff in 1780, pioneers who came with James Robertson built Heaton’s (also spelled Eaton’s) station.  It and two other forts (Nashborough and Freedland’s) withstood all Indian attacks and saved the Cumberland settlements.  On the river below were successively a buffalo ford, ferry, and Lock 1.  The home of Amos Heaton stood 100 feet north.", Latitude = "36.199949", Longitude = "-86.78763" });
					Markers.Add(new Marker {Number = 2, Title = "CAPTAIN JOHN RAINS Pioneer hunter and settler", Location = "SW corner of Rains Avenue and Merritt Street", MarkerText = "On Christmas 1779 he led his family and livestock across the frozen Cumberland and settled in this vicinity.  In 1784 he built a fort that enclosed the spring 75 yards east.  At James Robertson’s orders he often led a company of scouts against Indians.  His home was on this hill until he died in 1834, age 91.", Latitude = "36.13908", Longitude = "-86.76404" });
					Markers.Add(new Marker {Number = 3, Title = "SITE OF FIRST STORE", Location = "NE corner of Second Avenue North and Banks Street", MarkerText = "Lardner Clark came from Philadelphia in the early 1780’s with ten horses packed with piece goods, needles and pins.  He established Nashville’s first drygoods store by 1786, on a site 30 yards east.  The building, which served as store, tavern and dwelling, faced south and was known as “the house with the piazza.” 1786 date incorrect. Should have been 1783, per documentation on file.", Latitude = "36.165123", Longitude = "-86.777237" });
					Markers.Add(new Marker {Number = 4, Title = "NASHVILLE PLOW WORKS", Location = "SE corner of Eighth Avenue South and Palmer Place", MarkerText = "Site of a farm implement factory operated by Messrs. Sharp and Hamilton, previous to the War Between the States.  With the out-break of hostilities they reversed the Biblical injunction and produced swords of excellent quality for the Confederacy.  With the coming of the Federal Army, the making of swords was discontinued.", Latitude = "36.153444", Longitude = "-86.779458" });
					Markers.Add(new Marker {Number = 5, Title = "BATTLE OF NASHVILLE Shy's Hill", Location = "W side of Benton Smith Rd, South of Harding Place at bottom of Shy’s Hill Tl.", MarkerText = "On this hill was fought the decisive encounter of the Battle of Nashville December 16, 1864.  At 4:15 p.m. a Federal assault at the angle on top of the hill broke the Confederate line.  Col. W. M. Shy, 20th Tenn. Inf. was killed and Gen. T. B. Smith was captured.  The Confederates retreated over the Overton Hills to the Franklin Pike.", Latitude = "36.088026", Longitude = "-86.808237" });
					Markers.Add(new Marker {Number = 6, Title = "BATTLE OF NASHVILLE Stewart’s Line", Location = "corner of Granny White Pike and Sewanee Rd.", MarkerText = "Loring’s division of Stewart’s Corps, Hood’s Confederate Army of Tennessee, fought behind this stone wall Dec. 16, 1864.  All Federal attacks were beaten back until the Confederate line was broken a mile to the west.  The division retreated south through the hills toward Brentwood.", Latitude = "36.086529", Longitude = "-86.803815" });
					Markers.Add(new Marker {Number = 7, Title = "EAST NASHVILLE FIRE", Location = "E side of North First Street,  North of OldhamStreet intersection, across from Capitol LumberCo. building.", MarkerText = "Nashville’s worst disaster by fire occurred Wednesday, March 22, 1916. It began at 11:47 a.m. in the rear of Seagraves Planing Mill, 80 yards west, and was swept eastwardly by 44 to 51 mph gales.  It was brought under control at 4:30 p.m. near So. Tenth and Dew Streets.  648 buildings were burned, 1 life lost and 3,000 people left homeless.", Latitude = "36.175226", Longitude = "-86.774255" });
					Markers.Add(new Marker {Number = 8, Title = "THE NASHVILLE RACE COURSE", Location = "Vantage Way and Great Circle Rd. near Bush Lake.", MarkerText = "The Nashville Race Course, the “Burns Island Track,”   1828-1884, was .6 of a mile north.  Here Oct. 10, 1843, was run the then richest race in the world, the $35,000 Peyton Stakes, 4 mile heats, promoted by Bailie Peyton.  The winner owned by Thomas Kirkman, was renamed “Peytona.”  Ten Broeck and Thora also raced here. ", Latitude = "36.193084", Longitude = "-86.790799" });
					Markers.Add(new Marker {Number = 9, Title = "HOLY TRINITY EPISCOPAL CHURCH", Location = "615 Sixth Avenue South", MarkerText = "This building, renowned for its pure Gothic architecture and harmony of proportions, was designed by Wills & Dudley, of New York, in a style suggesting an English village church.  The cornerstone was laid May 7, 1852, by Bishop James Otey.  The church was used as a powder magazine by the Union Army for several months during the Civil War.", Latitude = "36.153183", Longitude = "-86.775587" });
					Markers.Add(new Marker {Number = 10, Title = "TWO RIVERS MANSION", Location = "In front of Two Rivers Mansion at 3130 McGavock Pike", MarkerText = "Built in 1859 by David H. McGavock, this mansion stands on land inherited by McGavock’s wife, Willie, from her father, William Harding.  The smaller house to the left was built in 1802.  Dr. James Priestley’s Academy, established about 1816, was located on the 1,100 acre farm 1 mile from the mansion on the Cumberland River bluff.", Latitude = "36.18974", Longitude = "-86.677263" });
					Markers.Add(new Marker {Number = 11, Title = "SAMUEL WATKINS1794-1880", Location = "2298 Rosa L Parks Blvd 36.193756, -86.806218", MarkerText = "", Latitude = "36.193756", Longitude = "-86.806218" });
					Markers.Add(new Marker {Number = 12, Title = "NASHVILLE’S FIRST PUBLIC SCHOOL", Location = "Hume-Fogg High School, 700 Broadway", MarkerText = "Nashville’s first public school, Hume School, opened here Feb. 26, 1855.  A three story brick building, the school employed 12 teachers and served all grades.  In 1874 high school classes were moved to Fogg School built on adjoining corner lot. Named for educators, Alfred E. Hume & Francis B. Fogg, the schools were replaced by Hume-Fogg in 1912.", Latitude = "36.159303", Longitude = "-86.781572" });
					Markers.Add(new Marker {Number = 13, Title = "MRS. JOHN DONELSON", Location = "Gallatin Pike (Hwy 31) near Myatt Drive intersection", MarkerText = "After Col. John Donelson was killed in 1785, his widow and family continued to live here in a log house.  In 1789 lawyers Andrew Jackson and John Overton boarded with the Donelsons.  Here Jackson met Rachel, the Donelson’s youngest daughter.  They married in 1791 and lived here until they acquired there own home across the Cumberland in 1792.", Latitude = "36.296439", Longitude = "-86.699898" });
					Markers.Add(new Marker {Number = 14, Title = "NASHVILLE CENTENNIAL 1780-1880", Location = "SW corner of intersection of Broadway and Eighth Avenue.", MarkerText = "The Centennial Exposition on this site in 1880 from April 23 through May 30, marked a century of progress since the founding of Nashville.  There were parades, oratory, music; historical, art and commercial exhibits; theatrical performances, and “the grandest display of fireworks ever seen in Nashville.”", Latitude = "36.158648", Longitude = "-86.782508" });
					Markers.Add(new Marker {Number = 15, Title = "POWDER-GRINDING WHEELS", Location = "Near present position of wheels in Centennial Park, by Park Plaza entrance", MarkerText = "These wheels used by the Confederacy to grind gunpowder at Augusta, Ga., in 1863-1864 were made in Woolwich, England and were shipped on the blockade runner “Spray,” via Mobile. After the war Gen. Miles purchased them for use at Sycamore Powder Mills, Cheatham County. They were exhibited at the Tennessee Centennial Exposition in 1897.", Latitude = "36.153003", Longitude = "-86.813964" });
					Markers.Add(new Marker {Number = 16, Title = "BELMONT MANSION", Location = "Belmont Campus in front of the mansion", MarkerText = "", Latitude = "36.135298", Longitude = "-86.794819" });
					Markers.Add(new Marker {Number = 17, Title = "CHICKASAW TREATY", Location = "Corner of Morrow Road and Terry Drive", MarkerText = "In 1783, Chickasaw chiefs met with white settlers at a spring 100 yards north and agreed on land rights—the Cumberland country for the settlers, the Tennessee River lands beyond the Duck River ridge for the Chickasaw. This tribe became firm friends of James Robertson and his people, but the settlement suffered many more raids by Cherokees and Creeks.", Latitude = "36.163513", Longitude = "-86.863273" });
					Markers.Add(new Marker {Number = 18, Title = "JOHNSON'S STATION", Location = "Harding Pike/ Memphis-Bristol Hwy and Vine Court", MarkerText = "A double log house and a few log cabins, partially picketed, stood here about 1790. On May 9, 1793, 4 children on their way to the spring were attacked by Indians. Three were scalped and killed. One escaped. The home of Charles Bosley, wealthy pioneer and a member of the Nickajack Expedition, later stood on this site.", Latitude = "36.129816", Longitude = "-86.839489" });
					Markers.Add(new Marker {Number = 19, Title = "MEHARRY MEDICAL COLLEGE", Location = "Meharry Medical College, D.B. Todd Boulvard entrance.", MarkerText = "Meharry Medical College, established in 1876 through the efforts of Dr. George W. Hubbard, Dr. William J. Sneed, and Samuel Meharry, is the only AMA Accredited, privately endowed, predominantly Negro medical school in the world. During its first 90 years of service, it trained more Negro physicians and dentists than any other institution.", Latitude = "36.166854", Longitude = "-86.805679" });
					Markers.Add(new Marker {Number = 20, Title = "RYMAN AUDITORIUM", Location = "Front wall of building", MarkerText = "Built 1891 as Union Gospel Tabernacle for religious revival meetings. Renamed Ryman Auditorium 1905 for steamboat captain Tom Ryman, the building’s chief contributor. The greatest musicians, actors, dancers, speakers, made the Ryman “the most famous one-night stand on the road.” Bought 1963 by WSM’s Grand Ole Opry which first performed here in 1941.", Latitude = "36.161149", Longitude = "-86.778818" });
					Markers.Add(new Marker {Number = 21, Title = "GLENDALE PARK", Location = "Intersection of Lealand and Tower Place", MarkerText = "Here, near the center of a 64-acre woodland park owned by the Nashville Railway & Light Co., the Glendale streetcar line turned back toward town.  The park opened in 1888 to attract passengers for the railway—originally steam, electric after 1893.  A zoo was added in 1912.  The park closed in 1932, a casualty of automobiles and the Depression.", Latitude = "36.096323", Longitude = "-86.790479" });
					Markers.Add(new Marker {Number = 23, Title = "CUMBERLAND PARK", Location = "State Fairgrounds 500 Wedgewood", MarkerText = "The Cumberland Fair and Racing Association sponsored harness racing here 1891-1894. The great match race between Hal Pointer of Tennessee and Direct of California occurred Oct. 21, 1891. Direct won all three heats in record time for a pacing race. Arion, Directum, Kremlin, Robt. J. raced here. Running races 1893-1906 preceded the State Fair 1906.", Latitude = "36.132745", Longitude = "-86.76492" });
					Markers.Add(new Marker {Number = 24, Title = "LOCKELAND SPRING", Location = "100 South Seventeenth Street", MarkerText = "Located 250 yds. S.E., this famous pioneer spring served Lockeland mansion on site of present school building. Home built by Col. Robert Weakley in early 1800’s and named for his wife, daughter of Gen. Matthew Locke of Salisbury, N.C. Spring water won prize at St. Louis Exposition in 1904, for its “unique mineral composition and salubrious quality.” ", Latitude = "", Longitude = "" });
					Markers.Add(new Marker {Number = 25, Title = "TRANSFER STATION SITE", Location = "Near corner of 3rd Ave. and Deaderick St.", MarkerText = "Site of electric street railway transfer station 1902-1940. Electric streetcar service began formally on April 30, 1889 replacing mule-drawn streetcars which had served the city since 1866. Final run for the electric streetcars was February 2, 1941 on Radnor line. Operation of bus system began Aug. 4, 1940 on Hillsboro-Sunset line", Latitude = "36.166454", Longitude = "-86.779287" });
				}
			}
		}
		```

## Add a Reference to the PCL
1. In the _Solution Explorer_, right-click the **HistoriCrawl.Droid > References** folder. Tap **Edit References**.
2. In the references window, tap the _Projects_ tab.
3. Check the checkbox next to the **HistoriCrawl.Portable** project.
4. Tap the **OK** button.


## Create a List of Markers
1. Update the Android application's **Main** layout
   1. Open **HistoriCrawl.Droid > Resources > layout > Main.axml** in _Source_ view
   2. Replace with this code block:

	   ``` xml
		<?xml version="1.0" encoding="utf-8"?>
		<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
		    android:orientation="vertical"
		    android:layout_width="match_parent"
		    android:layout_height="match_parent">
		    <ListView
		        android:id="@+id/markerListView"
		        android:layout_width="match_parent"
		        android:layout_height="wrap_content" />
		</LinearLayout>
	   ```

2. Get a handle on the list
   1. Open **HistoriCrawl.Droid > MainActivity.cs**
   2. Alter the `OnCreate` method as follows:

		``` csharp
		base.OnCreate(bundle);
		SetContentView(Resource.Layout.Main);

		// Get a handle on the list
		var markerList = FindViewById<ListView>(Resource.Id.markerListView);
		```
		\* _Resolve the **ListView** namespace with `using Android.Widget`_

3. Set the List adapter
   - Adapters can be thought of as the list's data source - from a data and layout perspective
   - Before we try anything fancy, let's set our list adapter to a generic ArrayAdapter
   
		``` csharp
		// Set the list adapter
		markerList.Adapter = new ArrayAdapter<Marker>(this, Android.Resource.Layout.SimpleListItem1, MarkerData.Markers);
		```
		\* _Resolve the **Marker** and **MarkerData** namespaces with `using HistoriCrawl.Portable;`_

## Test what we have so far
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

If everything is working so far, there should be a scrollable list of 25 Markers. Great!

## Set up List Item Taps
1. Subscribe to the List `ItemClick` event
	1. Open **HistoriCrawl.Droid > MainActivity.cs**
	2. Add the following to the end of the `OnCreate` method:
	
	``` csharp
	// Set the list ItemClick handler
	markerList.ItemClick += OnItemClick;
	```
2. Add the `OnItemClick` EventHandler callback method to **HistoriCrawl.Droid > MainActivity.cs**

   ``` csharp
	void OnItemClick(object sender, AdapterView.ItemClickEventArgs e)
	{
		var marker = MarkerData.Markers[e.Position];

		var dialog = new AlertDialog.Builder(this);
		dialog.SetMessage(marker.Title);
		dialog.SetNeutralButton("OK", delegate { });
		dialog.Show();
	}
	```

## Test List Item Tap
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

At this point, tapping on a list item should cause a popup box to display with the Marker title. Tap the **OK** button to close the popup.

## Customize the List Adapter
Showing the historical marker title is fine, but wouldn't it be better to show more?

1. Create a List Item layout
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Droid > Resources > layout** folder. Select **Add > New File**
   2. Choose **Android > Layout**
   3. Name it **MarkerRow**. Tap the _New_ button.
   4. Open **HistoriCrawl.Droid > Resources > layout > MarkerRow.axml** in _Source_ view
   5. Replace with this code block
   
	   ``` xml
	   <?xml version="1.0" encoding="utf-8"?>
		<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
		    android:orientation="horizontal"
		    android:layout_width="fill_parent"
		    android:layout_height="fill_parent"
		    android:minWidth="25px"
		    android:minHeight="25px"
		    android:background="#ffffffff"
		    android:paddingBottom="4dp">
		    <TextView
		        android:id="@+id/numberTextView"
		        android:layout_width="60dp"
		        android:layout_height="60dp"
		        android:textAppearance="?android:attr/textAppearanceLarge"
		        android:textColor="#ff000000"
		        android:gravity="center_horizontal|center_vertical"
		        android:layout_alignParentLeft="true"
		        android:layout_centerVertical="true"
		        android:padding="5dp" />
		    <TextView
		        android:id="@+id/titleTextView"
		        android:layout_toRightOf="@id/numberTextView"
		        android:text="--title--"
		        android:maxLines="1"
		        android:textAppearance="?android:attr/textAppearanceLarge"
		        android:textColor="#ff000000"
		        android:layout_width="wrap_content"
		        android:layout_height="wrap_content"
		        android:padding="5dp" />
		    <TextView
		        android:id="@+id/locationTextView"
		        android:layout_toRightOf="@id/numberTextView"
		        android:layout_below="@id/titleTextView"
		        android:text="--location--"
		        android:maxLines="1"
		        android:textAppearance="?android:attr/textAppearanceSmall"
		        android:textColor="#ff000000"
		        android:layout_width="wrap_content"
		        android:layout_height="wrap_content"
		        android:paddingLeft="5dp"
		        android:paddingBottom="5dp"
		        android:paddingRight="5dp"
		        android:ellipsize="end" />
		</RelativeLayout>
	   ```

2. Create a custom List Adapter
   1. In the _Solution Explorer_, right-click the **HistoriCrawl.Droid** Project. Select **Add > New File**
   2. Choose **General > Empty Class**
   3. Name it **MarkerAdapter**. Tap the _New_ button.
   4. Open **HistoriCrawl.Droid > MarkerAdapter.cs**
   5. Replace with this code block

	   ``` csharp
		using System.Collections.Generic;
		using Android.App;
		using Android.Views;
		using Android.Widget;
		using HistoriCrawl.Portable;

		namespace HistoriCrawl.Droid
		{
			public class MarkerAdapter : BaseAdapter<Marker>
			{
				Activity context;
				List<Marker> markers;

				public MarkerAdapter(Activity context, List<Marker> markers)
				{
					this.context = context;
					this.markers = markers;
				}

				public override Marker this[int position]
				{
					get
					{
						return markers[position];
					}
				}

				public override int Count
				{
					get
					{
						return markers.Count;
					}
				}

				public override long GetItemId(int position)
				{
					return position;
				}

				public override View GetView(int position, View convertView, ViewGroup parent)
				{
					var view = context.LayoutInflater.Inflate(Resource.Layout.MarkerRow, parent, false);

					var number = view.FindViewById<TextView>(Resource.Id.numberTextView);
					var title = view.FindViewById<TextView >(Resource.Id.titleTextView);
					var location = view.FindViewById<TextView >(Resource.Id.locationTextView);

					number.Text = markers[position].Number.ToString();;
					title.Text = markers[position].Title;
					location.Text = markers[position].Location;

					return view;
				}
			}
		}
	   ```
	   
3. Update list to use new adapter
	1. Open **HistoriCrawl.Droid > MainActivity.cs**
   2. Alter the `OnCreate` method by replacing the current list adapter implementation:

		``` csharp
		markerList.Adapter = new ArrayAdapter<Marker>(this, Android.Resource.Layout.SimpleListItem1, MarkerData.GetMarkers());
		```
		with the custom adapter:

		``` csharp
		markerList.Adapter = new MarkerAdapter(this, MarkerData.Markers);
		```

## Test the Custom Adapter
1. Launch Xamarin Android Player (or equivalent)
2. Choose the opened emulator from the device dropdown list in Xamarin Studio
3. Tap the **> _(Play)_** button to deploy the application to the emulator

When the application launches, the view will be visibly different. The row background is now white instead of the default black. The Marker's title is still prominently displayed in the row, but the Marker's number and location are now visible. 

Because the tap behavior wasn't changed, when a row is tapped, the Marker's title is still displayed. Tap the **OK** button to close the popup.