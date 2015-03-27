Upgrading the meta-data is achieved by running the upgrade_db.py script. We assume that new fields will only be added as the specification evolves; never deleted.

To upgrade to a newer version of the spec:

    cd flask
    python upgrade_db.py upgrade-data.txt 
    ( example upgrade-data.txt provided  - edit this file as needed).

The upgrade-data.txt in the example above specifies, what default fields you need to fill in for old data. This will only work for msod 1.0.6 and above.