## Message to everybody nearby

```pawn
stock MessageNearby(playerid, const message[], Float:range = 20.0)
{
    new Float:x, Float:y, Float:z;
    GetPlayerPos(playerid, x, y, z);
    foreach (new i : Player)
    {
        if (IsPlayerInRangeOfPoint(i, range, x, y, z)) SendClientMessage(i, -1, message);
    }
}
```

## Remove empty vehicles

```pawn
stock RemoveEmptyVehicles()
{
    foreach (new vehicleid : Vehicle)
    {
        new bool:used;
        foreach (new i : Player)
        {
            if (IsPlayerInVehicle(i, vehicleid))
            {
                used = true;
                break;
            }
        }
        if (!used) DestroyVehicle(vehicleid);
    }
}
```

## A queue of reports

A [PawnPlus list](PawnPlus-containers) with a whole array for every report:

```pawn
enum _:E_REPORT { ReportPlayer, ReportText[64] }
new List:Reports;

public OnGameModeInit()
{
    Reports = list_new();
    return 1;
}

stock AddReport(playerid, const text[])
{
    new report[E_REPORT];
    report[ReportPlayer] = playerid;
    strcat(report[ReportText], text, 64);
    list_add_arr(Reports, report);
}

stock RemoveReports(playerid)
{
    foreach (new report[E_REPORT] : List(Reports))
    {
        if (report[ReportPlayer] == playerid) iter_erase(foreach_iter(report), true);
    }
}
```

---

[<kbd>← PawnPlus containers</kbd>](PawnPlus-containers) [<kbd>Moving from foreach or y_iterate →</kbd>](Moving-from-foreach-or-y_iterate)
