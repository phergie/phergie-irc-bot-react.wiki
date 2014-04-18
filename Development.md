## Developing Plugins

Plugins are classes that implement the
[`PluginInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginInterface.php)
interface. This interface contains a single method, `getSubscribedEvents()`,
which returns an associative array in which the keys are event names and the
values are names of instance methods in the plugin class to handle those
events.

```php
<?php

use Phergie\Irc\Event\EventInterface;
use Phergie\Irc\Bot\React\EventQueueInterface;
use Phergie\Irc\Bot\React\PluginInterface;

class ExamplePlugin implements PluginInterface
{
    public function getSubscribedEvents()
    {
        return array(
            'irc.received.privmsg' => 'onPrivmsg'
        );
    }

    public function onPrivmsg(EventInterface $event, EventQueueInterface $queue)
    {
        // ...
    }
}
```

In the above example, `'irc.received.privmsg'` is an event name and
`'onPrivmsg'` is the name of a method in the `ExamplePlugin` class to handle
that event.

### Supported Events

* **irc.received.each** - occurs when any type of event is received from a server
* **irc.received.TYPE** - occurs when an event of type `TYPE` (e.g. `privmsg`) is received from a server
* **irc.sending.all** - occurs after an event has been processed by all plugins, at which point all responses have been enqueued
* **irc.sending.each** - occurs before any type of event is sent to a server
* **irc.sending.TYPE** - occurs before an event of type `TYPE` (e.g. `privmsg`) is sent to a server
* **irc.sent.each** - occurs after any type of event is sent to a server
* **irc.sent.TYPE** - occurs when an event of type `TYPE` (e.g. `privmsg`) is sent to a server

Valid values for `TYPE` are lowercase strings that include the following:

* [IRC client commands](http://tools.ietf.org/html/rfc1459.html#section-4.2), e.g. `'privmsg'` or `'notice'`;
* [IRC server reply names](http://tools.ietf.org/html/rfc1459.html#section-6), e.g. `'err_nosuchnick'` or `'rpl_listend'`; and
* [CTCP client commands](http://www.irchelp.org/irchelp/rfc/ctcpspec.html) prefixed with the string `'ctcp.'`, e.g. `'ctcp.action'`.

Note that the bot handles sending [connection registration events](http://tools.ietf.org/html/rfc1459.html#section-4.1), so there's no need for a plugin to do so, but plugins can still subscribe to these events.

### Event Handlers

Event handler methods typically accept two parameters:
* `$event`, an object that contains data about the event and implements [`EventInterface`](Even://github.com/phergie/phergie-irc-event/blob/master/src/EventInterface.php)
or subinterfaces of it such as
[`UserEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/UserEventInterface.php),
[`ServerEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/ServerEventInterface.php),
and [`CtcpEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/CtcpEventInterface.php);
and
* `$queue`, an object used to send events back to the server that sent the
original event and implements
[`EventQueueInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventQueueInterface.php), a subinterface of [`GeneratorInterface`](https://github.com/phergie/phergie-irc-generator/blob/master/src/GeneratorInterface.php) where most of its methods are found.

### Custom Events

TODO

### Logging

TODO

## Customization

TODO

## Tests

To run the phergie-irc-bot-react unit test suite:

```
curl -s https://getcomposer.org/installer | php
php composer.phar install
cd tests
../vendor/bin/phpunit
```