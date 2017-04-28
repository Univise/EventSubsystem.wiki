Two steps are involved in the setup of a listener: setup of the handler functions itself and the registration to the event system. Fortunately, both steps are incredibly simple.

A handler function must be declared as UFunction and have the following signature: void Name(Type&) where Type is a direct or indirect child of FEventBase. Note that you are accepting a reference here, not a copy of the event, which is essential for modifying interactive events. Although it seems quite counter-intuitive, the system also expects a non-const reference for informing events - the reason being the limitations of Unreal's reflection system. Here is a model event handler for our FPreEntityTakeDamageEvent, created in the previous chapter:

    UFUNCTION()
    void OnPreEntityTakeDamageEvent(FPreEntityTakeDamageEvent& Event)
    {
        Event.Damage += 42.f; // 42 is a nice number so increase the damage with it
    }