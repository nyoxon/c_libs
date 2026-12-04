## Vector

`Vector` is a simple generic and dynamic array. It is so simple that any Vector containing dynamically allocated types must implement a Destructor callback function, which will be called to free the memory associated with those elements. Jokes aside, the implementation is actually quite simple and the existence of a destructor function is useful as hell.

As mentioned above, within vector_free, the function will iterate over all elements of the vector and call Vector::destroy for each of them.

You should pass this function when creating the vector, but the program does not perfom any checks in this regard, after all, the responsability is yours

A clone callback may be set by the owner when elements require a type-aware copy. Without it, operations that copy elements copy their bytes only. Vector cannot infer whether a shallow copy is valid or who owns any resources referenced by those bytes.

vector_push, vector_insert and vector_replace do not consume their input pointer; they copy the element bytes. If the caller intends to transfer ownership of resources in the copied value, it must treat the source value as relinquished and must not destroy or reuse those resources through the source afterward. This is still a bytewise copy: pointer fields keep the same addresses, and the pointed-to allocations are neither cloned nor transferred automatically. The caller must define which value owns each resource and ensure destruction cannot free the same resource more than once.

Many of the functions do not return an error; intead, they actually cause the program to crash if something goes wrong :D

It is expected that the elements within the vector will be of the same type, however, the only thing that this implementation cares about is the size of the type. Therefore, one could certainly create a vector of different types that all have the same size, but why would you? In reality, you can create a vector containing different types of elements that have different sizes, given that vector_push does not check the size of the element being added. However, the implementation relies on the invariant that the sizes and types are the same

# Pointer invalidation

Vector does not track, update or repair pointers into its storage. Whoever holds such a pointer is responsible for knowing when it becomes invalid.

Vector::data points to a contiguous block. Operations that may grow the vector (vector_push, vector_insert, vector_reserve, vector_realloc) can call realloc and move that block. Operations that insert or remove elements also shift elements inside the block. vector_free releases the block.

Consequently, any pointer obtained from vector_get, vector_get_const, Vector::data, or pointer arithmetic over it:

becomes invalid after an operation that may reallocate the vector;
becomes invalid after an insert/remove if it points to a shifted or removed element;
becomes invalid after vector_free.
This applies to the element slots themselves. If an element owns separate heap memory, that inner allocation is a different object with its own lifetime and must be managed by the element's type.

## Warning

Do not keep a borrowed element pointer as long-lived state. Re-fetch it by index after any mutation of the vector. If a pointer is needed across a mutation, the holder must guarantee the vector will not reallocate or shift the pointed-to element, or must copy the value first.
The same rule applies transitively: a type that embeds a Vector and exposes pointers/indices derived from it is responsible for updating or invalidating those derived values whenever the vector changes. 