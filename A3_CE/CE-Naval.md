## CE - Naval

### CE_Naval_Ships
![HMS Plymouth](https://i.imgur.com/LH48agS.jpeg)
![HMAS Sydney](https://i.imgur.com/4lT7Kv4.jpeg)

#### Description: 
Is the parent file for the entire mod.

#### Assets Provided:
- Land_Destroyer_01_interior_04_F
    - Edits the Hangar Door, adding an actual sound effect.

- CE_Naval_Ships_SystemsTerminal
    - Adds a laptop, in which all functions and sounds can be controlled from: 
        - CE_Naval_Ships_Systems_GeneralQuarters
            - Sounds the General Quarters alarm sfx
        - CE_Naval_Ships_Systems_EmergencyAlarm
            - Sounds the Emergency alarm sfx
        - CE_Naval_Ships_Systems_DamageControl
            - Sounds the Damage Control alarm sfx
        - CE_Naval_Ships_Systems_Horn
            - Sounds the Ship Horn sfx
        - CE_Naval_Ships_Systems_ChemicalAlarm
            - Sounds the Chemical alarm sfx

- CE_Naval_Ships_ShipNames
    - Provides various premade ship names that can be used on the Jets DLC Destroyer. *Unknown if EF LPD can use them*
    - I have provided the EXACT filepaths, to be used when inputting a usertexture. 
        - Canada
            - LHD or LPD <br> Needs to be used on a usertexture, then aligned with said ship type <br> LHD or LPD is the suggested use, as this ship name is fictional.

                - HMCS Yukon (Fictional)
                ![HMCS Yukon (Fictional)](https://i.imgur.com/OJPJeTl.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\CAN\Yukon.paa
                ```

            - [Type 26 aka River Class](https://en.wikipedia.org/wiki/Type_26_frigate#Royal_Canadian_Navy)
                - HMCS Moose (Fictional)
                ![HMCS Moose (Fictional)](https://i.imgur.com/EmUpyXt.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\CAN\Moose.paa
                ```

                - HMCS Fraser
                ![HMCS Fraser](https://i.imgur.com/Jn97HAk.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\CAN\Fraser.paa
                ```

                - HMCS Mackenzie
                ![HMCS Mackenzie](https://i.imgur.com/Vi836NT.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\CAN\Mackenzie.paa
                ```

                - HMCS Saint-Laurent
                ![HMCS Saint-Laurent](https://i.imgur.com/Ky1yitM.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\CAN\SaintLaurent.paa
                ```

        - Australia
            - [Type 26 aka Hunter Class](https://en.wikipedia.org/wiki/Type_26_frigate#Royal_Australian_Navy)
                - HMCS Sydney (Fictional)
                ![HMAS Sydney (Fictional)](https://i.imgur.com/XCZEisj.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\AUS\Sydney.paa
                ```
                
                - HMCS Flinders
                ![HMAS Flinders](https://i.imgur.com/GjTtbZK.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\AUS\Flinders.paa
                ```

                - HMCS Hunter
                ![HMAS Hunter](https://i.imgur.com/9tKO5JY.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\AUS\Hunter.paa
                ```

                - HMCS Tasman
                ![HMAS Tasman](https://i.imgur.com/7NbrZQb.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\AUS\Tasman.paa
                ```
        
        - United Kingdom
            - [Type 26](https://en.wikipedia.org/wiki/Type_26_frigate#Royal_Navy)
                - HMS Plymouth (Fictional)
                ![HMS Plymouth (Fictional)](https://i.imgur.com/e6xXJKs.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Plymouth.paa
                ```

                - HMS Sheffield
                ![HMS Sheffield](https://i.imgur.com/Bbt9VaU.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Sheffield.paa
                ```

                - HMS Belfast
                ![HMS Belfast](https://i.imgur.com/hgMmzIP.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Belfast.paa
                ```

                - HMS Birmingham
                ![HMS Birmingham](https://i.imgur.com/QSc8B5Q.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Birmingham.paa
                ```

                - HMS Cardiff
                ![HMS Cardiff](https://i.imgur.com/CJZhjTa.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Cardiff.paa
                ```

                - HMS Edinburgh
                ![HMS Edinburgh](https://i.imgur.com/AzSUorb.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Edinburgh.paa
                ```

                - HMS Glasgow
                ![HMS Glasgow](https://i.imgur.com/2kAwGHb.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Glasgow.paa
                ```

                - HMS London
                ![HMS London](https://i.imgur.com/vVB37kE.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\London.paa
                ```

                - HMS Newcastle
                ![HMS Newcastle](https://i.imgur.com/69ZppKF.png)
                ```
                \CE_Naval_Ships\Data\ShipNames\UK\Newcastle.paa
                ```
             
#### Addons Required:
```
CE_MAIN",
"CE_Naval_SFX"
```

### CE_Naval_SFX

#### Description: 
Provides Naval Sound Effects. <br>
Primarily being used in my other Naval pbos; but some sfx can be used by anyone, see below. <br>

#### Assets Provided:
- CE_Naval_SFX_Alarms
    - These alarms, *should* be able to be played via Zeus.
    
       - CE_Naval_SFX_Alarms_DamageControl
        [CE_Naval_SFX_Alarms_DamageControl](https://www.dropbox.com/scl/fi/cc7g98okxabw0e8urk8ug/DamageControl.ogg?rlkey=xj54vklz0nyalrlemhnfhqkcl&st=osa6pdsq&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\DamageControl.ogg
        ```

        - CE_Naval_SFX_Alarms_Emergency
        [CE_Naval_SFX_Alarms_Emergency](https://www.dropbox.com/scl/fi/r210h7j3jolbevo8lr5fh/Emergency.ogg?rlkey=k1594545obgocx63irzf4y8k9&st=9gkbgnae&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Emergency.ogg
        ```

        - CE_Naval_SFX_Alarms_GeneralQuarters1
        [CE_Naval_SFX_Alarms_GeneralQuarters1](https://www.dropbox.com/scl/fi/lnzejbtipaun7bk6o6aac/GeneralQuarters1.ogg?rlkey=5ri4yezt1chip3s9a3my99y3a&st=8mpu27iv&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\GeneralQuarters1.ogg
        ```

        - CE_Naval_SFX_Alarms_GeneralQuarters2
        [CE_Naval_SFX_Alarms_GeneralQuarters2](https://www.dropbox.com/scl/fi/tje092g1qg580nl4pr1rv/GeneralQuarters2.ogg?rlkey=btw6b9j1lgfst1l381b9mbg3x&st=r8zriybz&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\GeneralQuarters2.ogg
        ```

        - CE_Naval_SFX_Alarms_HangarDoor1
        [CE_Naval_SFX_Alarms_HangarDoor1](https://www.dropbox.com/scl/fi/fvbspekfgl2hgynftkorg/HangarDoor1.ogg?rlkey=0dbla5g5wqey0xyf1ahawe5bw&st=2de18hem&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\HangarDoor1.ogg
        ```

        - CE_Naval_SFX_Alarms_HangarDoor2
        [CE_Naval_SFX_Alarms_HangarDoor2](https://www.dropbox.com/scl/fi/f8ikblo8zgugq64myiwzh/HangarDoor2.ogg?rlkey=wsob69tqsrupaulrf02evio2y&st=h9em4wdr&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\HangarDoor2.ogg
        ```

        - CE_Naval_SFX_Alarms_Horn
        [CE_Naval_SFX_Alarms_Horn](https://www.dropbox.com/scl/fi/aeigjpnb2wzy8h9nhvla2/Horn.ogg?rlkey=vtzeqlg2llymyid0kohm1p11q&st=51r02apm&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Horn.ogg
        ```

        - CE_Naval_SFX_Alarms_Radar
        [CE_Naval_SFX_Alarms_Radar](https://www.dropbox.com/scl/fi/hidvi5d3da2bncv0jj2j2/Radar.ogg?rlkey=j25wm32pwmj6iinypvh2jdr3l&st=42no2v5v&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Radar.ogg
        ```

        - CE_Naval_SFX_Alarms_WeaponFiring
        [CE_Naval_SFX_Alarms_WeaponFiring](https://www.dropbox.com/scl/fi/5m3cn6u8uzapcibqyvu7r/WeaponFiring.ogg?rlkey=9d30kivvaqtgstke0ji9w95bh&st=fzqmqo4g&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\WeaponFiring.ogg
        ```

        - CE_Naval_SFX_Alarms_Chemical
        [CE_Naval_SFX_Alarms_Chemical](https://www.dropbox.com/scl/fi/55phsardhnx0uws7681is/Chemical.ogg?rlkey=5pb2hcnxcc0y1us13mpznfjpx&st=i5cv0atf&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Chemical.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert1
        [CE_Naval_SFX_Alarms_Alert1](https://www.dropbox.com/scl/fi/5ek2v0yit8sd8kl76ovbd/Alert1.ogg?rlkey=80acwd3k76ygnaj30rm0pixqp&st=de98mxvn&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert1.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert2
        [CE_Naval_SFX_Alarms_Alert2](https://www.dropbox.com/scl/fi/869rniz2dajdxyfrai54x/Alert2.ogg?rlkey=ksojhy4sex245gcdzpe73w8wp&st=29p3uhao&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert2.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert3
        [CE_Naval_SFX_Alarms_Alert3](https://www.dropbox.com/scl/fi/121xfr0lbjcbbf26c1tme/Alert3.ogg?rlkey=s1fj367kemlcxh1me1fzfcqkg&st=pp65acb3&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert3.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert4
        [CE_Naval_SFX_Alarms_Alert4](https://www.dropbox.com/scl/fi/x441uebrvw046fugbruy9/Alert4.ogg?rlkey=ace6jhs1liok5izympxcyyjk6&st=tc33nrhd&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert4.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert5
        [CE_Naval_SFX_Alarms_Alert5](https://www.dropbox.com/scl/fi/2yjdw49rww725r0rp4klz/Alert5.ogg?rlkey=ts1laoqvzmbxtfu23xdstogyf&st=tg9zonbs&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert5.ogg
        ```

        - CE_Naval_SFX_Alarms_Alert6
        [CE_Naval_SFX_Alarms_Alert6](https://www.dropbox.com/scl/fi/ry0y80184gp75pj5fh248/Alert6.ogg?rlkey=xpq4nqfx49l3g2q5dv5lqdy99&st=rhzxi1jc&dl=0)
        ```
        \CE_Naval_SFX\sfx\alarms\Alert6.ogg
        ```

#### Addons Required:
```
CE_MAIN"
```

### CE_Naval_Weapons

#### Description: 
Provides Naval Weapon Systems. <br>
Is parent file for my other Naval Weapon System pbos. <br>

#### Assets Provided:
- CE_Naval_Weapons_B_Ship_Gun_dark_01_F
    - Adds additional Mk.45 with dark blue texture
    - Texture sourced from [Aegis's open source repositery](https://github.com/senicluxus/A3_Aegis_Public_Releases/tree/main).

- CE_Naval_Weapons_B_Ship_MRLS_dark_01_F
    - Adds additional Mk.41 with dark blue texture
    - Texture sourced from [Aegis's open source repositery](https://github.com/senicluxus/A3_Aegis_Public_Releases/tree/main).

#### Addons Required:
```
"CE_MAIN",
"CE_Naval_SFX"
```