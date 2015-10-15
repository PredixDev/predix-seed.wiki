#What 
  This document takes you through the importance and how to do of [newrelic](http://newrelic.com/) monitoring

#Why
  The first rule of thump for a cloud applications
>If you can't measure it , You Can't Tweak it. 

New relic acts as your friend in getting stats on the performance of your application running on the cloud.

#How To

1. Figure out which newrelic service you have to bind to in cloudfoundry market place ``` cf m | grep -i newrelic ```
2. create a service instance of new relic ``` cf  cs newrelic-predix standard  newrelic ```
3. Update the ``` manifest.yml ``` to bind to ```newrelic``` service that was created in Step 2,
4. in the nginx.conf (If present), add the following code location : Explanations below [1] 

        #nginx_status
        location /nginx_status {
            stub_status   on;
            access_log   off;
            allow 127.0.0.1;
            deny all;
        }

5. Push the application and the go to your newrelic dashboard @ https://rpm.newrelic.com/accounts/910444/plugins/14519 . You can see your newrelic account page @ https://devcloud.swcoe.ge.com/devspace/display/PABYJ/New+Relic+Service+Broker+for+Cloud+Foundry


#Explanations 
1. Why Add ``` /nginx_status ``` location in Step 5 ?

   The newrelic agent that monitors nginx is developed by [nginx](https://www.nginx.com/nr-plugin/) and it uses the output of [stub_status](http://nginx.org/en/docs/http/ngx_http_stub_status_module.html) to monitor the health of nginx.

2. Can I change the location to anything other than ``` /nginx_status``` ?

 No, As of now, the [buildpack](https://github.com/muymoo/staticfile-buildpack) only supports the url as ``` /nginx_status ``` , Check the [configuration file](https://github.com/muymoo/staticfile-buildpack/pull/8/files#diff-43229869db3c009780f64297840a99a0R46) for more details 
