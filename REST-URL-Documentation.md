Welcome to the PlaneSpotterDataAPI wiki for the REST controllers.
{...} are path variables

                  REQUEST PATH                                                   REQUEST BODY                            RESPONSE
Upload:  
                  /data/api/upload/frames                                        JSON Frame array                        OK

Download:
                  /data/api/download/all                                          -                                       JSON Frame array
                  /data/api/download/count                                        -                                       JSON Integer object
                  /data/api/download/id={id}                                      -                                       JSON Frame object
                  /data/api/download/between/target={target}&min={min}&max={max}  -                                       JSON Frame array
                  /data/api/download/area/{latTopLeft}&{latBottomRight}
                                          &{lonTopLeft}&{lonBottomRight}          -                                       JSON Frame array
                  /data/api/download/icao/icao={icao}                             -                                       JSON Frame array
                  /data/api/download/callsign/callsign={callsign}                 -                                       JSON Frame array
 