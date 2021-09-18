This is my place to document things I've found about YouTube and it's API. The examples for some of these may not last forever.

## Comments missing channel information

https://www.youtube.com/watch?v=aWAod8ZmAuc&lc=Ugy9fRFjedh7r5c1lZJ4AaABAg

The channel looks blank on the webpage and the API returns no information for it either: blank authorDisplayName, blank authorChannelUrl, and the default authorProfileImageUrl.

```json
{
  "kind": "youtube#comment",
  "etag": "Bs_q22LbPeL3w2zGepNLVIBvzD8",
  "id": "Ugy9fRFjedh7r5c1lZJ4AaABAg",
  "snippet": {
    "textDisplay": "Look it is work...thanks !",
    "textOriginal": "Look it is work...thanks !",
    "authorDisplayName": "",
    "authorProfileImageUrl": "https://yt3.ggpht.com/a/default-user=s48",
    "authorChannelUrl": "",
    "canRate": true,
    "viewerRating": "none",
    "likeCount": 0,
    "publishedAt": "2018-04-11T15:02:51Z",
    "updatedAt": "2018-04-11T15:02:51Z"
  }
}
```
[comments.list API Explorer](https://developers.google.com/youtube/v3/docs/comments/list?apix_params=%7B%22part%22%3A%5B%22snippet%22%5D%2C%22id%22%3A%5B%22Ugy9fRFjedh7r5c1lZJ4AaABAg%22%5D%7D)

## Limit for playlistItems.list

There is an undocumented limit of 20,000 videos you can retrieve from any playlist (channel uploads and otherwise) with a YouTube API key.

[StackOverflow issue](https://stackoverflow.com/q/64339715/2650847)

## Channels with extremely long names

The limit for channel titles as of today is [30 characters](https://developers.google.com/youtube/v3/docs/channels). However, this limit can be broken by [modifying client side validation in one of YouTube's features](https://youtu.be/iqMrGb0MaKY?t=284).

https://www.youtube.com/channel/UChLNLQ6r-aGrIFWo_1A9tKQ (383 characters)

```json
{
  "title": "JACKSEPICYOUTUBECHANNELFULLOFFUNTIMESANDFUNHIRICKXHASNOTHINGONMEIAMTHESUPERIORCHANNELIHAVEMORECHARACTERSTHANALLOFJACKSYOUTUBECHANNELSCOMBINEDHAHAHAHAIHAVEMORECHARACTERSTHANJACKSUCKSATLIFEJACKSUCKSATSTUFFJACKMASSEYWELSHJACKSUCKSATGEOGRAPHYJACKSUCKSATCLIPSSAMSMELLSOFAPRICOTSJACKSUCKSATPOPUPPIRATEETCETCIMAGINETHISONAPLAYBUTTONJESUSCHRISTBTWPLEASESUBSCRIBETHANKYOUVERYMUCHHIRICKXxXxXX",
  "description": "hey guys suscribe",
  "publishedAt": "2021-07-10T15:13:12.443555Z",
  "country": "GB"
}
```
[channels.list API Explorer](https://developers.google.com/youtube/v3/docs/channels/list?apix_params=%7B%22part%22%3A%5B%22snippet%22%5D%2C%22id%22%3A%5B%22UChLNLQ6r-aGrIFWo_1A9tKQ%2CUCDPhSOl_Zz26Gg9Kit_OkRw%2CUC_g-yxm_VHmFfUvgEE8ZwOA%2CUCbqb18xg2_9n92LRe-w6_4g%22%5D%7D)

Other examples using this same trick

- https://www.youtube.com/channel/UCDPhSOl_Zz26Gg9Kit_OkRw (451 characters)
- https://www.youtube.com/channel/UC_g-yxm_VHmFfUvgEE8ZwOA (451 characters)
- https://www.youtube.com/channel/UCbqb18xg2_9n92LRe-w6_4g (100 characters)

## More from YouTube

On the sidebar YouTube under 'More from YouTube' there are several subsections of categorized media. These are 'channels' though they are not really channels but they do have channel ids and urls.

- https://www.youtube.com/channel/UCqVDpXKLmKeBU_yyt_QkItQ (YouTube Originals)
- https://www.youtube.com/channel/UC4R8DWoMoI7CAwX8_LjQHig (Live)
- https://www.youtube.com/channel/UClgRkhTL3_hImCAmdLfDE4g (Movies & Shows base)
- https://www.youtube.com/channel/UCrpQ4p1Ql_hG8rKXIKM1MOQ (Fashion & Beauty)
- https://www.youtube.com/channel/UCtFRv9O2AHqOZjjynzrv-xg (Learning)
- https://www.youtube.com/channel/UCEgdi0XIXXZ-qJOFPf4JSKw (Sports)

[YouTube Gaming](https://www.youtube.com/gaming) looks the same and should have a channel id and url like the rest but I have been unable to find its channelId.

## 