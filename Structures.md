> Home ▸ **Structure Examples**

During our design steps, our team were absolutely certain that the user of this package should have absolute control over their data. In this data-oriented design we have created a system that is as complicated or simple as you wish it to be.

# Simple Example

This is a trivial example of how easy it is to access and use all of the functionality Retrievable offers. In this example we will implement KeyRetrievable and show an object then placed into both Memcache and Datastore for later  retrieval.

```Go
package main

import (
	"github.com/Esseh/retrievable"
	"golang.org/x/net/context"
	"google.golang.org/appengine"
	"google.golang.org/appengine/datastore"
)

// A is an example structure implementing KeyRetrievable
// The goal of A is to return it's value and the ID it was stored with
type A struct {
	Value string

	// We will mark the ID as not to be stored in either Datastore or Memcache
	ID string `datastore:"-" json:"-"`
}

// This is the function to implement Retrievable, A in this context
// knows the Kind it is a part of and that it's key is a string.
func (a *A) Key(ctx context.Context, key interface{}) *datastore.Key {
	return datastore.NewKey(ctx, "tableA", key.(string), 0, nil)
}

// This is the other function to implement KeyRetrievable,
// now when retrieved A will have it's key in ID.
func (a *A) StoreKey(key *datastore.Key) {
	a.ID = key.StringID()
}

func Example(w http.ResponseWriter, r *http.Request) {
	ctx := appengine.NewContext(req)

	a := A{}
	a.Value = "Example Information"

	// Now that A implements KeyRetrievable, we may use the associated functions.
	retrievable.PlaceInDatastore(ctx, "Key Value", &a)
}
```