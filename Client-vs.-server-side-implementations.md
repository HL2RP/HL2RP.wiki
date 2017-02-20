+------------+---------+
|    Type    |  MySQL  |
+------------+---------+
| Header     | Top Row |
| Auto Align | On      |
+------------+---------+


------------------------------
| col1 | col2 | col3 |
------------------------------
| data1 | data2 | data3 |
------------------------------


<table>
    <tr>
        <td>Feature</td>
        <td>Client side (Standalone)</td>
        <td>Server side (HL2DM)</td>
    </tr>
    <tr>
        <td>Player vs. NPC death notices</td>
        <td>Extending player_death event functionality (parameters) to handle these cases</td>
        <td>Workarounding player_death event using a fake bot with the name of last NPC involved in the death</td>
    </tr>
</table>