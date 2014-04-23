## Developing Plugins

Plugins are classes that implement the
[`PluginInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginInterface.php)
interface. This interface contains a single method, `getSubscribedEvents()`,
which returns an associative array in which the keys are event names and the
values are names of instance methods in the plugin class to handle those
events.

```php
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

#### IRC Events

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

IRC event handler methods typically accept two parameters:

* `$event`, an object that contains data about the event and implements [`EventInterface`](Even://github.com/phergie/phergie-irc-event/blob/master/src/EventInterface.php)
or subinterfaces of it such as
[`UserEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/UserEventInterface.php),
[`ServerEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/ServerEventInterface.php),
and [`CtcpEventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/CtcpEventInterface.php);
and
* `$queue`, an object used to send events back to the server that sent the
original event and implements
[`EventQueueInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventQueueInterface.php), a subinterface of [`GeneratorInterface`](https://github.com/phergie/phergie-irc-generator/blob/master/src/GeneratorInterface.php) where most of its methods are found.

One exception to this is the `'irc.sending.all'` event, which takes only the `$queue` parameter.

#### Plugin Events

The bot does not provide any means by which plugins can directly access each other, short of injecting one into another via configuration. These events provide a more flexible means of detecting if a plugin is loaded and getting access to the corresponding object when one is.

* **plugin.each** - occurs when any plugin is loaded
* **plugin.global** - occurs when a plugin that is not connection-specific is loaded
* **plugin.connection** - occurs when a plugin that is connection-specific is loaded
* **plugin.all** - occurs after all plugins have been loaded

With the exception of the `'plugin.all'` event, each of the above events receives the plugin object (that implements [`PluginInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginInterface.php)) that was loaded as its first parameter. The `'plugin.connection'` event receives the associated connection object (that implements [`ConnectionInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/ConnectionInterface.php)) as its second parameter.

The `'plugin.all'` event receives an array of global plugins as its first parameter and an array of connection objects (from which plugin objects can be retrieved using their `getPlugins()` method) as its second parameter.

### Asynchronous and Timed Events

To have a plugin execute a method on a short (normally sub-second) interval, have it subscribe to the `'irc.tick'` event. To have more control over the interval, your plugin must access the [event loop](https://github.com/reactphp/event-loop#eventloop-component) of the bot's client. For this to happen, the plugin must implement [`LoopAwareInterface`](https://github.com/phergie/phergie-irc-client-react/blob/master/src/LoopAwareInterface.php). Thought this is trivial to do, a shortcut to doing so is to extend [`AbstractPlugin`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/AbstractPlugin.php), which provides an implementation of the interface.

In order to execute the code necessary to register a timed callback with the event loop using [its related methods](https://github.com/reactphp/event-loop/blob/fd0986dfd8814dd92a05e6481ba6c4b6ca54cf3e/LoopInterface.php#L46-105), you must gain access to the plugin object at a point after the event loop has been injected into it. To do this, have the plugin subscribe to one of the plugin events, such as `'plugin.all'`.

```php
use Phergie\Irc\Client\React\LoopAwareInterface;
use Phergie\Irc\Bot\React\PluginInterface;
use React\EventLoop\LoopInterface;

class Plugin implements PluginInterface, LoopAwareInterface
{
    protected $loop;

    public function setLoop(LoopInterface $loop)
    {
        $this->loop = $loop;
    }

    public function getSubscribedEvents()
    {
        'plugin.all' => 'addTimedCallback',
    }

    public function addTimedCallback(array $plugins, array $connections)
    {
        $this->loop->addPeriodicTimer(
            5,                            // Every 5 seconds...
            array($this, 'timedCallback') // ... execute this callback
        );
    }

    public function timedCallback()
    {
        // ...
    }
}
```

### Custom Events

In addition to the core supported events that plugins can send and receive, they can also communicate with each other by sending and receiving custom events. To do this, they must implement [`EventEmitterAwareInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventEmitterAwareInterface.php). Though this is relatively trivial to do, as the interface only contains a single `setEventEmitter()` method, a shortcut to doing so is to extend [`AbstractPlugin`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/AbstractPlugin.php), which provides an implementation of the interface.

Once obtained via `setEventEmitter()`, the event emitter object (which implements [`EventEmitterInterface`](https://github.com/igorw/evenement/blob/master/src/Evenement/EventEmitterInterface.php)) has an `emit()` method that can be used to emit an event that any plugins subscribed to it will receive.

```php
$eventEmitter->emit('namespace.event.subevent', $parameters);
```

Event names are specified as strings. They are conventionally namespaced to avoid naming collisions with other plugins, with name segments delimited using periods.

`$parameters` is an array of parameter values received by event handler methods of subscribed plugins.

**Important**: In order for core logic that supports [[connection-specific plugins|Usage#connection-specific-plugins]] to work, one of these values contained in `$parameters` must associate the emitted event with a connection. Supported values for this purpose include a connection object (i.e. one that implements [`ConnectionInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/EventInterface.php)) or an event object (i.e. one that implements [`EventInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/EventInterface.php) with an associated connection object set via that event object's `setConnection()` method).

### Logging

Plugins can gain access to the same [logger instance used by core logic](Usage#logging) by implementing [`LoggerAwareInterface`](https://github.com/php-fig/log/blob/master/Psr/Log/LoggerAwareInterface.php). Though this is relatively trivial to do, as the interface only contains a single `setLogger()` method, a shortcut to doing so is to extend [`AbstractPlugin`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/AbstractPlugin.php), which provides an implementation of the interface.

Once obtained via `setLogger()`, the logger object can be used to log whatever events may be relevant to monitoring or debugging the plugin. In particular, one noteworthy shortcoming of Phergie's use of event callbacks is that there's no way to accurately attribute events sent by plugins in log messages (for debugging purposes) that isn't extremely hacky. As such, logging a message when a plugin sends an event is an advisable practice.

### Installation

Plugins are conventionally installed [[using composer|Usage#plugins]]. To support this, a [`composer.json` file](https://getcomposer.org/doc/04-schema.md) should be included with the plugin source code that provides information about the plugin and any [dependencies](https://getcomposer.org/doc/04-schema.md#package-links) it has on other plugins or libraries. See the `composer.json` files included with [[existing plugins|Plugins]] for examples.

### Tools

The `phergie-scaffold` tool was created to automate the creation of files commonly included by core plugin repositories. It was designed to be generic enough to support the creation of third-party plugins as well. See [its GitHub repository](https://github.com/phergie/phergie-irc-plugin-react-scaffold) for more information.

## Customization

### Dependencies

The bot is represented by the [`Bot`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/Bot.php) class, which is used by the [bot runner](https://github.com/phergie/phergie-irc-bot-react/blob/master/bin/phergie). In addition to the [[logger|Usage#logging]], this class supports replacing other dependencies via configuration.

* `'client'` - an object that implements [`ClientInterface`](https://github.com/phergie/phergie-irc-client-react/blob/master/src/ClientInterface.php) and is used for low-level IRC client-server interactions and emission of custom events, e.g. [`Client`](https://github.com/phergie/phergie-irc-client-react/blob/master/src/Client.php)
* `'parser'` - an object that implements [`ParserInterface`](https://github.com/phergie/phergie-irc-parser/blob/master/src/ParserInterface.php) and is used to parse data from streams of IRC interactions, e.g. [`Parser`](https://github.com/phergie/phergie-irc-parser/blob/master/src/Parser.php)
* `'converter'` - an object that implements [`ParserConverterInterface`](https://github.com/phergie/phergie-irc-event/blob/master/src/EventInterface.php) and is used convert parsed IRC interaction data into event objects, e.g. [`ParserConverter`](https://github.com/phergie/phergie-irc-event/blob/master/src/ParserConverter.php)
* `'eventQueue'` - an object that implements [`EventQueueInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventQueueInterface.php) and is used to queue and send events to IRC servers, e.g. [`EventQueue`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventQueue.php)

Here's an example configuration file that implements overrides of these dependencies:

```php
return array(
  'connections' => array(
    // ...
  ),
  'plugins' => array(
    // ...
  ),
  'client' => new My\Client,
  'parser' => new My\Parser,
  'converter' => new My\Converter,
  'eventQueue' => new My\EventQueue
);
```

### Plugin Processors

Plugins sometimes require some common form of dependency injection or other modification after they're loaded. This is handled by plugin processors, which can be set via the `'pluginProcessors'` configuration key as an array of objects implementing [`PluginProcessorInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginProcessor/PluginProcessorInterface.php). If no value is set, by default, the bot will use these plugin processors:

* [`EventEmitterInjector`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginProcessor/EventEmitterInjector.php) injects the plugin with the [[bot's client|Development#dependencies]] if the plugin implements [`EventEmitterAwareInterface`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/EventEmitterAwareInterface.php). If so, the plugin can use the client to emit events to which other plugins can subscribe.
* [`LoggerInjector`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginProcessor/LoggerInjector.php) injects the plugin with the same [[logger used by the bot|Usage#logging]] if the plugin implements [`LoggerAwareInterface`](https://github.com/php-fig/log/blob/master/Psr/Log/LoggerAwareInterface.php).
* [`LoopInjector`](https://github.com/phergie/phergie-irc-bot-react/blob/master/src/PluginProcessor/LoopInjector.php) injects the plugin with the [event loop](https://github.com/reactphp/event-loop#eventloop-component) used by the bot's client if the client implements [`LoopAccessorInterface`](https://github.com/phergie/phergie-irc-client-react/blob/master/src/LoopAccessorInterface.php) and the plugin implements [`LoopAwareInterface`](https://github.com/phergie/phergie-irc-client-react/blob/master/src/LoopAwareInterface.php). If so, the plugin can use the event loop to execute stream and timed operations.

## Tests

To run the phergie-irc-bot-react unit test suite:

```
curl -s https://getcomposer.org/installer | php
php composer.phar install
cd tests
../vendor/bin/phpunit
```