The library provides with MACROS to deal with structures that need to be available globally, and need to be created and destroyed:

```c
  entity_handler(turret, turret_new, turret_delete);
  turret* turret = entity_new("turret", turret);
  turret* turret = entity_get("turret");
  turret* turret = entity_get_as("turret", turret);
```

That is, supposing you have a structure `turret` with constructor `turret* turret_new()` and destructor `void turret_delete(turret*)`