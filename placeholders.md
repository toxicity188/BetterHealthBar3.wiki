this method can cause memory leaks depending on how the plugin providing the PAPI handles it.

typical example is javascript

# async PAPI
don't need to configure anything, just use "[papi:name]".

ex.`papi:cmi_user_name`

# built-in PAPI
if you can, this is the most recommended method.

comming soon