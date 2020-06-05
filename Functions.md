### `PickupCreate(pick_Function[23], pick_Model, pick_Type, Float:pick_X, Float:pick_Y, Float:pick_Z, pick_VirtualWorld = 0, pick_Interior = 0, pick_Playerid = 0, Float:streamdistance = STREAMER_PICKUP_SD)`

pick_Function - function that will be called when picking up the pickup.
other args from CreateDynamicPickup

**returns:** id of created pickup

Example:

``new PolicePickup;
OnGamemodeInit() {
	PolicePickup = PickupCreate("dynPoliceDetective", 19197, 23, 2545.0198, -2114.5449, 11.0047, 0);
	PickupSetAntiFlood(PolicePickup, 10);

	return 1;
}

Pickup:dynPoliceDetective(playerid, pickupid) { // указывать Pickup: обязательно
	return 1;
}``


### ``