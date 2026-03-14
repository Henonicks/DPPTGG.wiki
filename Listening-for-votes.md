You can set up a webhook at `https://top.gg/bot/<bot_id>/dashboard/integrations.`
### NOTE: only the v1 webhooks are supported.
In your file where you wish to run the listener, include the library:

```cpp
#include <dpptgg/topgg_listener.hpp>
```

First, let's discuss what we need. `dpptgg::listener` binds to a port via `dpp::http_server`, where the first argument of its constructor is the IP you want to bind to and the second is the port. Instead of `"0.0.0.0"`, which binds to every address, you can also specify whichever IP you want. Everything related to the server/handler itself goes in the constructor of the listener class. After the address, you give it a map of your webhook secrets. With multiple of them being able to be fed, you can listen to as many webhooks as you want. The last argument of the constructor is the callback, a function that's called whenever a request comes through.

Here I'm going to assume that you already have a `dpptgg::secrets_map` (an `std::map <std::string, dpptgg::secrets_vector>` where `dpptgg::secrets_vector` is an `std::vector <std::string>`). Let's name the object `secrets`. In that case the initialisation will look something like this:

```cpp
#include <dpptgg/topgg_listener.hpp>

int main() {
    dpptgg::listener listener("0.0.0.0", 1234, secrets,
        [](dpptgg::topgg_request const& request) {
            // request handler body
        },
        [](dpptgg::non_topgg_request const& request) {
            // if the request is not from top.gg or unsopported, this is executed
        }
    );
    
    listener.start(); // Start the underlying cluster so that the queued request actually gets made.
    return 0;
}
```

Inside the request handler body you have everything that top.gg provides on every vote/test: https://docs.top.gg/docs/API/v1/webhooks. The naming scheme of the objects inside the `request` object will follow the JSON body naming scheme. There is also a non-const pointer to `dpp::http_server_request` called `request`, in case you need the underlying request response object. Just make sure not to dereference when the callback function dies.

In case you receive a request about a vote on top.gg, `dpptgg::topgg_request::vote_type` will be equal to the enum value of `dpptgg::vote_types::vt_vote_create` or `dpptgg::vote_types::vt_webhook_test`. `dpptgg::vote_types` is a C-style enum, not an enum class and the first callback that's mentioned above will execute. If you receive a request that's not from top.gg or is not supported, you can choose to handle it with a function that goes after the first one. The second callback is default-initialised to an empty one, so if you don't need it, you don't have to initialise it yourself. The second callback takes in const reference to `dpptgg::non_topgg_request` and contains two members: a non-const pointer called `request` (like the previously mentioned one) and a `dpptgg::sender_identification_statuses` enum member called `status` which tells you what went wrong during the verification of the sender (when a request comes in, the library will verify whether it came from top.gg or not). The enum includes incompatibility with the request as a status.