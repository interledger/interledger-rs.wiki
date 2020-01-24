```
$ ag TODO
crates/interledger-settlement/src/core/types.rs
80:// TODO: Since we still haven't finalized all the settlement details, we might

crates/interledger-store/src/redis/lua/load_accounts.lua
13:-- TODO get rid of the two representations of account

crates/interledger-store/src/account.rs
27:    // TODO add additional routes

crates/interledger-store/src/redis/mod.rs
221:                                        // TODO make sure the interval stops
397:                // TODO this needs to be atomic with the insertions later,
399:                // TODO: Do not allow this update to happen if
601:    // TODO cache results to avoid hitting Redis for each packet
721:        from_account: Account, // TODO: Make this take only the id
752:        to_account: Account, // TODO: Make this take only the id
785:        from_account: Account, // TODO: Make this take only the id
837:        // TODO publish rate updates through a pubsub mechanism to support horizontally scaling nodes
851:        // TODO make sure it can't do script injection!
852:        // TODO cache the result so we don't hit redis for every packet (is that
953:        // TODO make sure it can't do script injection!
1100:    // TODO limit the number of results and page through them
1201:        // TODO replace this with a lua script to do both calls at once
1308:                    // TODO: This can be an expensive operation if this function
1597:                    // TODO allow separate configuration for burst limit
1645:                    // TODO make sure this doesn't overflow
1979:// TODO replace this with pubsub when async pubsub is added upstream: https://github.com/mitsuhiko/redis-rs/issues/183
2015:                // TODO we may not want to print this because the routing table will be very big

crates/interledger-service-util/README.md
5:TODO: UML Sequence charts for each service

crates/interledger-service-util/src/exchange_rate_providers/cryptocompare.rs
56:        // TODO don't copy the api key on every request

crates/interledger-service-util/src/exchange_rates_service.rs
24:// TODO should this whole file be moved to its own crate?
27:    // TODO we may want to make this async if/when we use pubsub to broadcast
33:    // TODO should this be on the API instead? That's where it's actually used
34:    // TODO should we combine this method with get_exchange_rates?
72:    // TODO can we make these non-'static?
123:            // TODO should this be applied differently for "local" or same-currency packets?

crates/interledger-service-util/src/echo_service.rs
69:        // TODO Define EchoPacket struct and implement From<&p[u8]> for it

crates/interledger-http/src/lib.rs
30:// TODO do we need all of these constraints?

crates/interledger-http/src/client.rs
121:                // TODO more specific errors for rate limiting, etc?
150:        // TODO can we get the body as a BytesMut so we don't need to copy?

crates/interledger-packet/src/oer.rs
107:            // TODO check for canonical length

crates/interledger-http/src/server.rs
71:                    // TODO don't copy ILP packet

crates/interledger-http/src/error/mod.rs
192:        // TODO Should implement request wide time

crates/interledger-api/src/lib.rs
69:// TODO should the methods from this trait be split up and put into the
96:    // TODO limit the number of results and page through them

crates/interledger-api/src/routes/node_settings.rs
24:// TODO add more to this response
151:            // TODO use one store call to look up all of the usernames
236:                    // TODO we should come up with a better way of ensuring

crates/interledger-api/src/routes/accounts.rs
66:    // TODO can we make any of the Filters const or put them in lazy_static?
110:                    // TODO differentiate between server error and not found
221:                    // TODO need more information
287:            // TODO reduce the number of store calls it takes to get the balance
395:                    // TODO give a different error message depending on what type of error it is
415:                    // TODO return the response without instantiating an SpspResponder (use a simple fn)
435:            // TODO don't clone this
446:                            // TODO this shouldn't take multiple store calls
453:                            // TODO return the response without instantiating an SpspResponder (use a simple fn)
521:            // TODO we may want to make this trigger the CcpRouteManager to request
689:        // TODO: Make this not require the username in the token
709:        // TODO: Make this not require the username in the token
741:        // TODO: Make this not require the username in the token

crates/ilp-node/tests/redis/btp.rs
51:        // TODO make sure this field can exactly match the outgoing token on the other side

crates/ilp-node/tests/redis/exchange_rates.rs
83:// TODO can we disable this with conditional compilation?

crates/ilp-node/tests/redis/prometheus.rs
164:                                // TODO check the specific numbers of packets
185:                                // TODO check the specific numbers of packets

crates/ilp-node/src/google_pubsub.rs
82:        // TODO make sure the client uses HTTP/2
148:                                            // TODO should there be an ID?

crates/ilp-node/src/metrics.rs
55:    // TODO replace these calls with the counter! macro if there's a way to easily pass in the already-created labels

crates/ilp-node/src/main.rs
51:        // TODO remove this line once this issue is solved:

crates/ilp-node/src/node.rs
240:    // TODO when a BTP connection is made, insert a outgoing HTTP entry into the Store to tell other
261:        // TODO: store a Url directly in InterledgerNode rather than a String?
344:                            // TODO we might not want to expose the internal account ID in the error
358:            // TODO try reconnecting to those accounts later

crates/interledger-ccp/src/routing_table.rs
34:        // TODO use parallel iterator

crates/interledger-ccp/src/lib.rs
97:// key = Bytes, key should be Address -- TODO
104:    // TODO should we have a way to only get the details for specific routes?

crates/interledger-ccp/src/packet.rs
66:    // TODO change debug to format this as hex
219:    // TODO switch this to use the Address type so we don't need separate parsing logic when implementing Debug

crates/interledger-ccp/src/server.rs
44:// TODO should the route expiry be longer? we use 30 seconds now
268:        // TODO stop sending updates if they are in Idle mode
272:            // TODO what happens if they can send to us but we can't send to them?
509:                // TODO If we start charging or paying for CCP broadcasts we'll need to
804:        // TODO this might not be the right place to send our prefix
812:                // TODO what should we include here?

crates/interledger-service/src/trace.rs
4:// TODO see if we can replace this with the tower tracing later

crates/ilp-cli/src/interpreter.rs
21:    SchemeErr(()), // TODO: should be part of UrlError, see https://github.com/servo/rust-url/issues/299
297:        args.insert("routing_relation", String::from("Parent")); // TODO: weird behavior when deleting and re-inserting accounts with this
298:                                                                 // TODO should we set different parameters?

crates/ilp-cli/src/parser.rs
45:            //AppSettings::SubcommandRequiredElseHelp, // TODO: re-enable this
47:        // TODO remove this line once this issue is solved:
98:            // TODO: when we have a glossary of HTTP API options, add their descriptions to these
169:            // TODO: when we have a glossary of HTTP API options, add their descriptions to these
301:    // TODO: this endpoint currently only works with user authorization, not admin authorization

crates/interledger-stream/src/client.rs
64:    // TODO can/should we avoid cloning the account?
84:                // TODO make this configurable -- in different scenarios you might prioritize
170:                // TODO enforce min exchange rate
189:                // TODO don't copy the data
284:        // TODO should we check the fulfillment and expiry or can we assume the plugin does that?
291:                // TODO check that the sequence matches our outgoing packet
363:                // TODO handle STREAM errors
391:        // TODO maybe don't have loops here and in try_send_money

crates/interledger-stream/src/server.rs
196:// TODO send asset code and scale back to sender also
212:    // TODO avoid copying data
239:    // TODO reject if they send data?
245:                // TODO will returning zero here cause problems?

crates/interledger-btp/src/lib.rs
198:    // TODO should this be an integration test, since it binds to a port?

crates/interledger-btp/src/client.rs
103:            // TODO check that the response is a success before proceeding

crates/interledger-btp/src/service.rs
64:    // TODO support multiple connections per account
96:    // TODO is there some more automatic way of knowing when we should close the connections?
158:        // TODO do we need all this cloning?
191:                  // TODO Send error back

crates/interledger-stream/src/packet.rs
24:        // TODO predict length first
119:        // TODO handle decryption failure
126:        // TODO don't copy the whole packet again
139:        // TODO save num_frames?
267:            // TODO don't ignore errors if the packet is just invalid

crates/interledger-btp/src/server.rs
52:                // TODO set max_message_size once https://github.com/seanmonstar/warp/pull/272 is merged
155:            // TODO make sure warp's websocket responds to pings and/or sends them to keep the
229:            // TODO: should we error if the client sends something other than a binary or ping packet first?

crates/interledger-btp/src/oer.rs
10:// TODO test traits
22:            // TODO check for canonical length
28:        // TODO handle if the length is too long
74:    // TODO should this return a Bytes type or a Buf?
84:            // TODO check for canonical length
90:        // TODO handle if the length is too long

crates/interledger-spsp/src/lib.rs
19:// TODO should these error variants be renamed to remove the 'Error' suffix from each one?
60:        // TODO also accept non-URL safe

crates/interledger-btp/src/packet.rs
156:        // TODO make sure this isn't copying the contents
244:        // TODO check that the code is only 3 chars

docker/Dockerfile
9:# TODO: investigate using a method like https://whitfin.io/speeding-up-rust-docker-builds/

docker/run-testnet-bundle.js
71:            // TODO: The outgoing token and HTTP url should be replaced with the new format
153:            // TODO this should pass in an XRP secret so it doesn't use a new account each time

docker/ilp-cli.dockerfile
9:# TODO: investigate using a method like https://whitfin.io/speeding-up-rust-docker-builds/

```