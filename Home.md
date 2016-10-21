How use the API, you can find under this link:
http://api.freevodstream.com/api-doc/#/

    {
      "response": "OK",
      "data": {
        "1": {
          "baseUrl" : "http://api.freevodstream.com/",
          "name": "Action Trailers",
          "default_action": "Action",
          "thumbnail": "http:\/\/api.freevodstream.com\/images\/logo_vs_small.png"
          }
        }
      }
    }




  Install channel:
  $token=https%3A%2F%2Fwww.freevodstream.com%2Fchannels%2Ftest.json


    $url="intent://channel?channel=".$token."#Intent;scheme=freevod;package=xyz.affiliate_solutions.androidplayerapp;  S.browser_fallback_url=market%3A%2F%2Fdetails%3Fid%3Dxyz.affiliate_solutions.androidplayerapp%26ah%3DQzD0J2cpCw9_66IovStOd0FjxwM%26hl%3Dde%26referrer%3Dutm_source%3Dtest%26utm_content%3D".$token.";S.market_referrer=utm_source%3Dtest%26utm_content%3D".$token.";end";