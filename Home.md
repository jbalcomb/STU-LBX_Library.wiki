Welcome to the Simtex Universe - LBX Library wiki!  

---

Program Flow, for Client Applications  

In-Game vs. Not In-Game  
Per Game & Version  
By Resource Type  

---

Load Entire LBX File (); -> Access LBX Record ();  

Load LBX File Header (); -> Load LBX Record (); -> Access LBX Record ();  

...
By Resource Type:  

Load Font ();  
Load Palette ();  
Load Image ();  
Load Animation ();  
Load Sound ();  
Load Music ();  

---

Extract/Export/Dump Resources (NOT In-Game):  

Given 1+ LBX files...  
```
For Each LBX File:
    
    Load LBX File ();
    
    For Each LBX File Entry:
        
        If LBX_RECORD_TYPE_IMAGE:
            
            Export LBX Image ();
```
