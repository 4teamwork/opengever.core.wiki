First start the site in debug mode to get a python prompt.
```
bin/instance0 debug
```

Then use debug helpers to get access to the plone site.
```
>>> from opengever.maintenance.debughelpers import setup_debug_mode
>>> setup_debug_mode()
INFO: Using Plone Site 'plone'.
>>> plone
<PloneSite at /plone>
```

Get the plone object with restricted traverse
```
>>> dossier = plone.restrictedTraverse('folder/dossier')
>>> dossier
<DossierContainer at /plone/folder/dossier>
```

We need the annotation storage. This is where the attributes are stored.
```
>>> from opengever.dossier.behaviors.dossier import IDossier
>>> attrStorage = IDossier(dossier)
>>> attrStorage
<plone.behavior.annotation.AnnotationsFactoryImpl object at 0xb4cb1cc>
```

Now modify the attribute.
```
>>> attrStorage.end
datetime.date(200, 7, 5)
>>> import datetime
>>> attrStorage.end = datetime.date(2003, 7, 5)
>>> attrStorage.end
datetime.date(2003, 7, 5)
```

And write your change to the database.
```
>>> import transaction
>>> transaction.commit()
```