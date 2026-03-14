#### *poke!*

To use the poker, you need to include it via:

```cpp
#include <dpptgg/topgg_poker.hpp>
```

The `dpptgg::poker` class takes in a token that you need for authorisation. The v1 token works for both the v0 and v1 endpoints, so if you have that, you're good to go. To grab one, go to `https://top.gg/bot/<bot_id>dashboard/integrations` and scroll down just slightly until you see the "Create Token" button.

### Note: According to my experience, if you're on mobile, you can't see the actual dashboard. If you're one of the sickos who develop on mobile, my respect to you, but also, you probably need to switch to a desktop view. Your browser should support it.

The member functions of the poker class that were actually made for poking look mostly like `<api_request_name>(<arguments_to_request_with>, <callback_function>)` or the other way around. `dpptgg::poker` includes both v0 and v1 endpoint requests. That's why some functions take in a callback defined in either the `dpptgg::v0` or the `dpptgg::v1` namespace. The callback always has a copy of the underlying `dpp::http_request_completion_t` object called `request`. If you're GETting a value, it's going to be provided in the callback's `value` member as an `std::variant` holding the expected type, upon success. If there has been an error, the type that the variant will hold will be `std::monostate` (an empty struct). The callback object also has a helper `get` function that does the `std::get` for you so you don't have to wrap an object in a random-looking function.

Now, let's get a bunch of votes and check if we failed:

```cpp
#include <dpptgg/topgg_poker.hpp>

int main() {
    dpptgg::datetime start_date; // feed a date to get the votes starting with. Up to a year in the past.
    poker.get_votes(start_date, [&poker](dpptgg::v1::request_completion_t const& callback) {
        if (callback.is_error()) {
            dpptgg::v1::requested_votes_t const& votes = callback.get <dpptgg::v1::requested_votes_t>().cursor;
            std::string_view const cursor = votes.cursor;
            // You can make the same request with the cursor instead of a start date to get new cursors that were made after you have made this request.
        }
        else {
            // top.gg's error JSON documentation is as good as non-existent so just try a bunch of fields and hope for the best
        }
    });
    poker.start(); // Start the underlying cluster so that the queued request actually gets made.
    return 0;
}
```

The v0 endpoint never gives you error JSONs so you'll have to figure out what went wrong based on the mood.

It's important to know which classes are used in which requests. Here's a list:

V0:
- `std::monostate` - error, universal
- `requested_bots_t` - `get_bots`
- `server_count_t` - `get_server_count`
- `voted_state_t` - `[[deprecated]] get_user_vote`

V1:
- <std::monostate> - error, universal
- `requested_project_t` - `get_current_project`
- `requested_votes_t` - `get_votes`
- `vote_status_t` - `get_vote_status_by_user`

Also, if you wish to do something with the underlying cluster, like set up the D++ logging for it, use the non-const pointer returned by `dpptgg::poker::get_cluster()`.
