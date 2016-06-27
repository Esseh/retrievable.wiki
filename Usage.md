> Home ▸ **Usage Examples**

A large part of our concern when creating Package:Retrievable was that storage and subsequent be as simple as possible. This page is to highlight how simple it is, once implemented, to use our product.

For all parts of this page, we will assume that you have a structure (we will call ours `A` for these examples) that implements at minimum interface retrievable. For assistance and examples on accomplishing this, check [Structure Examples](Structures)

All of our functions use the following three prefixes: `Place, Get, Delete` These are the backbone of the project and do as the label indicates: _"Places an object into it's corresponding container"_, _"Gets or Retrieves said object back from container"_, and finally, _"Deletes indicated object from container(s)"_

# Datastore

We will begin our examples in Datastore. This is the most likely single container you will use in your own projects. As stated above, each container has three functions. Datastore's specific ones are:
```
PlaceInDatastore
GetFromDatastore
DeleteFromDatastore
```

The following is an example of creation of an object, retrieval and subsequent deletion from Datastore. Note that in this example, due to Datastore's well known _eventual_ consistency issue, that this example would not behave correctly in application.

```Go
func Example(w http.ResponseWriter, r *http.Request) {
	ctx := appengine.NewContext(req)

	// For this example, we assume that A has implemented
	// at minimum interface: Retrievable. In our example,
	// A assumes a key value of string.
	a := A{}
	a.Value = "Example Information"

	// Now that A implements Retrievable, we may use the associated functions.
	akey, putErr := retrievable.PlaceInDatastore(ctx, "Example Key", &a)
	// akey is a datastore key indicating the location a has been placed.
	// putErr is a possible datastore error and should be checked.

	b := A{}
	getErr := retrievable.GetFromDatastore(ctx, "Example Key", &b)
	// getErr is also a possible datastore error and should as well be checked.
	// Furthermore, if getErr is nil, memory of "Example Key" using the key function
	// of A{} should now be in variable b.

	delErr := retrievable.DeleteFromDatastore(ctx, "Example Key", &b)
	// Same as before, delErr is a possible datastore error thrown upon
	// deletion of the item at "Example Key" created by A{}.Key()
}
```

# Memcache 

Our next container example is Memcache. Noted above was Datastore's eventual consistency problem; this structure's volatile nature is countered by it's strongly constant behavior. As before, the three basic functions exist for this container, and an extra function to update the storage time of a Memcached object. 
```
PlaceInMemcache
GetFromMemcache
DeleteFromMemcache
UpdateMemcacheExpire
```

The following is an example of creation of an object, retrieval, extension of expiration and subsequent deletion from Memchache.

```Go
func Example(w http.ResponseWriter, r *http.Request) {
	ctx := appengine.NewContext(req)

	// For this example, we assume that A has implemented
	// at minimum interface: Retrievable. In our example,
	// A assumes a key value of string.
	a := A{}
	a.Value = "Example Information"
	// Now that A implements Retrievable, we may use the associated functions.

	putErr := retrievable.PlaceInMemcache(ctx, "Example Key", &a, time.Hour)
	// putErr is a possible memcache error and should be checked.

	b := A{}
	getErr := retrievable.GetFromMemcache(ctx, "Example Key", &b)
	// getErr is also a possible memcache error and should as well be checked.
	// Furthermore, if getErr is nil, memory of "Example Key" should now be in variable b.

	updateErr := retrievable.UpdateMemcacheExpire(ctx, "Example Key", time.Minute)
	// updateErr is same as before.

	delErr := retrievable.DeleteFromMemcache(ctx, "Example Key")
	// Same as before, delErr is a possible memcache error thrown upon
}
```

# Both Datastore and Memcache

Finally, we have the combination of both Memcache and Datastore. These functions will attempt to optimize placement and retrieval by preferring memory stored in Memcache if it exists. This allows for fast rewrites to data while still maintaining the issue of consistency. Our functions for this are:
```
PlaceEntity
GetEntity
DeleteEntity
```

The following is an example of creation of an object, retrieval and subsequent deletion from Datastore and Memcache.

```Go
func Example(w http.ResponseWriter, r *http.Request) {
	ctx := appengine.NewContext(req)

	// For this example, we assume that A has implemented
	// at minimum interface: Retrievable. In our example,
	// A assumes a key value of string.
	a := A{}
	a.Value = "Example Information"
	// Now that A implements Retrievable, we may use the associated functions.

	akey, putErr := retrievable.PlaceEntity(ctx, "Example Key", &a)
	// akey is a datastore key indicating the location a has been placed.
	// putErr is a possible error and should be checked.

	b := A{}
	getErr := retrievable.GetEntity(ctx, "Example Key", &b)
	// getErr is also a possible error and should as well be checked.
	// Furthermore, if getErr is nil, memory of "Example Key" using the key function
	// of A{} should now be in variable b.

	delErr := retrievable.DeleteEntity(ctx, b.Key(ctx, "Example Key"))
	// Same as before, delErr is a possible error thrown upon
	// deletion of the item at "Example Key" created by A{}.Key()
}
```