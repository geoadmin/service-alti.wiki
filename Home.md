Welcome to the service-alti wiki!

### Zeitreiehen service

    params = {
                    'mapExtent': ','.join(map(str, mapExtent)),
                    'imageDisplay': imageDisplay,
                    'geometry': str(center[0]) + ',' + str(center[1]),
                    'geometryType': 'esriGeometryPoint'
                }



     $ curl "https://api3.geo.admin.ch/rest/services/ech/MapServer/ch.swisstopo.zeitreihen/releases?geometry=660000.0,190000.0&sr=21781&imageDisplay=2851,1884,256.0&geometryType=esriGeometryPoint&mapExtent=656463.402778,187662.847222,663536.597222,192337.152778"
    
    {"results": ["18641231", "18691231", "18711231", "18751231", "18891231", "18911231", "19031231", "19231231", "19281231", "19311231", "19411231", "19531231", "19581231", "19691231", "19761231", "19811231", "19871231", "19931231", "19991231", "20071231"]}l
