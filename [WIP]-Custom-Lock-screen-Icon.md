Some head units will send their custom icon over to the mobile device. The way you can accesses this icon is implementing the following code in your class that implements IProxyListenerALM.

```` Java

    @Override
    public void onOnSystemRequest(OnSystemRequest notification){
        sendMessageResponse(notification);

        if(notification.getRequestType() == RequestType.LOCK_SCREEN_ICON_URL){ //This gives us the url of the image to download
            String url = notification.getUrl();
            downloadLockScreenIcon(url);
        }
    }

    private void downloadLockScreenIcon(final String url){
        new Thread(new Runnable(){

            @Override
            public void run(){
                lockScreenIcon = HttpUtils.downloadImage(url);
            }
        }).start();
    }
````