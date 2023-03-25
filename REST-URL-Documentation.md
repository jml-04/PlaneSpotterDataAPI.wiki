<br>Welcome to the PlaneSpotterDataAPI wiki for the REST controllers.
<br>{...} are path variables
<br>
 <br>                 REQUEST PATH                                                   REQUEST BODY                            RESPONSE
<br>Upload:  
  <br>                /data/api/upload/frames                                        JSON Frame array                        OK
<br>
<br>Download:
 <br>                 /data/api/download/all                                          -                                       JSON Frame array
  <br>                /data/api/download/count                                        -                                       JSON Integer object
  <br>                /data/api/download/id={id}                                      -                                       JSON Frame object
   <br>               /data/api/download/between/target={target}&min={min}&max={max}  -                                       JSON Frame array
   <br>               /data/api/download/area/{latTopLeft}&{latBottomRight}
     <br>                                     &{lonTopLeft}&{lonBottomRight}          -                                       JSON Frame array
    <br>              /data/api/download/icao/icao={icao}                             -                                       JSON Frame array
    <br>              /data/api/download/callsign/callsign={callsign}                 -                                       JSON Frame array
 