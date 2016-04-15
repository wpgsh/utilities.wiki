Jets Multitenant Configuration

Thingswise Confidential

Copyright (c) 2015-2016, Thingswise, LLC. All rights reserved.

This material is proprietary to Thingswise, LLC. All rights reserved. The methods and techniques described herein are considered trade secrets and/or confidential. Reproduction or distribution, in whole or in part, is forbidden except by express written permission of Thingswise, LLC.
Date 	Author 	Notes
01/01/2016 	Shi-Wan Lin 	Initial revision

This document is about the configuration of the streaming data processing and distribution framework application for HTTP, jets. All the configuration files are applied to all the jets runtime instances.
Roles for Configuration Management

There are two primary roles in managing the jets configurations:

    System Admins who manage the system level configurations which include
        sec-config.json
        log-config.json
        app-config.json

    All of the above configuration files should reside at the system configuration directory ${sysConfig}/runtime/jets.
    Project Admins who manage the project level configurations for specific projects that reside at ${sysConfig}/projects/{scope}/{project}/jets. Project configuration files are javascripts files that may include function definitions. ## Security Configuration The security configuration file ${sysConfig}/runtime/jets/sec-config.json contains security related configuration parameters, e.g. encryption keys, credentials and URLs for accessing services external to jets. It also defines service parameters with which the external services are be accessed by the tenant projects within jets. This file should be encrypted at store in a production environment. Below is an example of part of the configuration concerning external services in the security configuration file:

{
  "systemServices": {
    "metadataStore": {
      "methods": ["SELECT", "INSERT"],
      "url": ["cassandra://cassandra/metadata"]
    },
    "dataStore": {
      "methods": ["SELECT"],
      "url": ["cassandra://cassandra/data"]
    },
    "metricUpdate": {
      "methods": ["POST"],
      "url": ["http://172.17.42.1:8080/gator"],
      "resource": "/:resource/:scope/:project/:stream"
    }
  }
}

In the example above, the dataStore is a cassandra service limited to the SELECT operation at the data keyspace of the internal Cassandra cluster of the given URL. The metadataStore is a cassandra service limited to both the SELECT and INSERT operations at the metadata keyspace. Similarly, the metricUpdate is an HTTP service limited to the POST method at the given URL with a path prefix of /gator and appended with a set of subpath, as defined in the resource field, to be replaced by parameters provided in the runtime dynamically (see later section for details).
Application Configuration

The application configuration file ${sysConfig}/runtime/jets/app-config.json contains common framework level configuration parameters for jets applicable to all the tenant projects. The set of configuration parameters also apply to all instances of a jets cluster. Among other things, it provides the paths to the respective project configuration files. The hierarchy structure of tenants is /scopes/projects. Though each project runs as an independent tenant, the scope allows the grouping the projects together under one customer for easy management. At this time, there is no data sharing between projects even when they are under the same scope (customer).

{
  "scopes": {
    "customer1": {
      "projects": {
        "project1": {
          "configFile": "/cfg/var/projects/customer1/project1/jets/customer1-project1-jets.js"
        }
      }
    },
    "customer2": {
      "projects": {
        "project1": {
          "configFile": "/cfg/var/projects/customer2/project1/jets/customer2-project1-jets.js"
        }
      }
    }
  }
}

Project Configuration

A project configuration specifies how data stream received by the system are processed before it is sent to the aggregation and analytics services for a specific project. It is a javascript file containing custom functions for customizing the data stream processing.

Diagram of Project Configuration

(This is the link - before getting the github content thingy working: https://drive.google.com/open?id=0B8udDkdY0lVhaUpjZkJKSzQ3YWM )
Framework

A framework, a.k.a. jets, is a multitenant container that manages and runs one or more customer projects. Each of the customer projects is treated as a tenant, segregated from other tenant projects. The framework receives data streams from client applications (apps or devices) and route them to the appropriate projects, provides named services to the projects to complete the processing. As the last step, the framework finally sends the result to the next services such as gator, an aggregation, rule-engine and analytic service.
Project

A project is a named object encapsulating the data stream injection and processing functions for a customer application. It provides the specification how the incoming data streams are processed before they are sent to the next set of services.

A project consists of one or more named input data streams, each usually representing a unique message type requiring specific processing. A project defines one or more data (processing) engine to specify how to process the data streams. The same data engine can be used for one or more data streams. See later sections for details on data engine.

The project structure is as follow (please see here for a real sample configuration):

module.exports.project = {
  streams: [
    {
      name: 'input.kpi',
      state: 'enabled',
      keys: [{
        key: 'myKey',
        secret: 'mySecret',
        expiration: 0
      }],
      engine: engineConfig
    },
    {
      name: 'input.alerts',
      state: 'enabled',
      exposure: 'internal',
      engine: engineConfig
    }
  ]
};

    streams: an array of one or more input data streams, exposed to the external clients.
        name: the name of the steam. It is required and must be unique within the project. It should only comprise of alphanumerical characters between 3 to 255 characters in length. Together with the scope name (usually corresponding to the customer name) and project name, it maps to a unique HTTP URL at which the specific input data stream are received by jets. In other words, the project and stream names are used to map an input data stream to a data engine. The path portion of the corresponding URL identifying the stream is in the form of:

  /metrics/:scope/:project/:stream

    state: the operational parameter indicating state of the stream. If set to false, the corresponding input data stream will be rejected. Optional with default to true;

    keys: an array of key:secrete pairs for authenticating the input data stream. At least one pair of them must be defined for a stream. When receiving an input stream, the framework iterates through this key array until it finds an unexpired match before accepting the stream input. The key-pairs must be securely provided to the clients that use it to send in the input data streams. The clients must secure any key-pair it is provided. Key-pairs in use must be periodically updated. Expired key-pairs will be removed by the framework.

    The key-pairs are used by the clients in the Base64 encoded form of username:password according to the HTTP Basic Auth scheme.
        key: a string of length between 64 to 128 bytes. Required.
        secrete: a random string of length between 64 to 128 bytes. Required.
        expiration: a value specifying the epoch time at which the key expires. A zero value indicates it does not expire (not recommended).
    exposure: sometime jets is used to route and processing data stream received within the system. In this case, the customer key-pairs are not used. Instead, internally maintained keys are used. In this case, set the value of exposure to true.
    engine: the configuration of a data engine (see below). It is required.

Data Engine, topology and Stage

A data (processing) engine is a named object specifying how to process one or more data streams, including supplementary or supporting data streams needed to process the raw input data streams. A engine can be considered as a collection of data (processing) topologies, each topology consists of a number of connected data (processing) stages.

A data stage is a logical processing structure encapsulating a few mini-steps required to process a data stream. The mini-steps include processing such as extract, normalize, parse, validate and transform.

A data topology consists of a number of data stages linked together as specified by the target structure (see later section) in each of the stages. It can be a list or graph. As the input data streams being processed by the stages, they are passed from one stage to another within the topology until the processing is completed.

To summarize, a data engine consists of a number of data stages. These data stages can be connected together to form a topology. The head (leading) data stage in a topology will be exposed as a stream in the project configuration to receive inputs to the topology. Therefore, within an engine, there can be multiple topologies.

A data stage can also fan out its output streams to multiple (next) data stages and to join these streams back later at a point in the topology.

An input stream consists of one or more data tuples that is normally processed independent of each other. In an input stream, one or more data tuples can be received together as a data batch. The jets framework receives the input data in a streaming mode. It greedily processes the received data stream and gathers the data tuples into a batch before invoking a data topology from an engine. Within the topology, the streaming data are processed in batches: a data stage processes all the data tuples in a data batch before passing it to the next stage in the topology. The control of the data batch processing is only passed back to the jets framework after all the data tuples in the batch has been processed.

An data stage can receive input streams passively (as a listener in a server mode). It can also actively retrieves data from a service as a client triggered by another data stage or by a timer.

For example, a data stage receives an event from an input stream from a client source. The event data may contains a device ID along with other information. To fully process the event, additional metadata about the device may be retrieved, e.g. by querying a device metadata store using the device ID. The original event data then can be combined with the device metadata to form a complete data tuple to be processed in the next stage. In this case, the query service is an active service executed by the framework on the request of the data engine, triggered by the original event from the input stream. The data stage that retrieves data from other services is specified with a name service in the service object in the data stage (see later section).

As another example, a timer triggered stream can periodically call an external service and in turn be processed by an internal data topology. This is useful for updating some internal database, e.g. metadata, periodically.
Data Engine

An example structure of a data engine is as follow:

var engineConfig = {
  name: "kpi",
  route: function(data, context) {
    return context.stream;
  },
  topology: [
      name: 'input.main-kpi',
      source: {
        parse: tw.parseEscapedDoubleQuotedCSV(),
        fields: [
          'id',
          {name: 'timestamp', handlers: tw.epoch()},
          'status',
          {
            name: 'mac',
            handlers: [
              function(v) { return v.replace(/:/g,''); }, // remove colons;
              tw.required()
            ],
            policy: 'drop-tuple',
          },
          {name: 'us-snr', handlers: [function(v) { return v.replace(/[',"]/g,'');}, tw.number()]}
        ],
      },
      target: {
        nextStage: 'devices-by-devicekey-query-for-kpi',
      }

    },
  ]
}

One thing to note is that the engine configuration takes a polymorphism for its structures - the same structure can be specified in multiple forms allowing simple configuration be specified simply while supporting complex structures as well.

    name: the name of the engine; type: string - unique within the project; required.
    route: (advanced) a function for routing an input stream in the data engine to an appropriate data stage; type: function; optional with default to the function shown above (which route the steam on the steam name).
        arguments:
            data: the input stream data in its received format.
        return: a name of a data stage in the engine.
        example (see the context section later for more details for the context):

      function(data, context) {
        if (context.stream === 'input.kpi') {
           return 'input.kpi';
        }
      }

    topology: an array of linked data stages through which input data streams are processed and sent out to the next tier of processing, e.g. data aggregation or analytics.

stream context

A context object is assigned to every new batch of stream data as a container storing the processing states as the data batch move across various data stages. It is referred to as an argument in many of the custom functions. It should be treated as an opaque objects with the following data fields and functions exposed to the custom functions:

    project: the name of the project.
    stream: the name of the stream.
    ip: the ip address of the client from which the data is received - it may not be present.
    setData: a function inserts a data object into the context. It takes a data key (string) and a data object as input, and return the data object inserted if successful else null.
    getData: a function returns a data object by the data key from the context. It takes a data key (string) as input and return the data object retrieve from the context if successful else null.
    assertData: a function asserts the existence of the requested data. It takes a data key or an array of data keys as input and returns true if the data key exists else false.
    setStatus: a function sets the status for the context to a status value; it returns true if the value is one of the three values of ['success', 'partial', 'failed'] else 'failed'.
    assertStatus: a function asserts the status of the context in the data topology. It takes one of the three levels of status, ['success', 'partial', 'failed'] and return true if the last status of the data topology equals to or better than the specified values else false. (Success is better than partial (success) which is better than failed.) If either assert function returns false, the processing of the current stream data terminates. The assert functions can be used in the target function as

 if (!context.assertData('dataKey')) return;
 if (!context.asserStatus('success')) return;
   /* now do something useful */

    feed: (advanced) a function feeds data into another named data processing stage to continue the processing.
        prototype: javascript function(data, dataStageName)
        arguements:
            data: an array of JSON objects, each of which is an independent processing unit.
            dataStageName: the name of the data processing stage to which the data are fed to trigger the next stage of processing.
        return: none.
    end: (*advanced) a function completes the processing of the current batch of data in the engine.
        prototype: javascript function(err, data)
        arguements:
            err: an error string to indicate an error - set to null if there is no error. If set to none-null, the data field will be ignored.
            data: an array of JSON objects, representing the final processing result of the current batch of data, as the output of the engine. Set to null when in error.
        return: none
    appendError: (*advanced) a function to append an error message to the error array of the context so it can be log for debug purpose. It takes a string with no return.

Data Stage

    name: The name of the data stage; type: string; required; unique within the topology.
    source: An object specifies the processing steps for the data stage; required.
    target: An object describes which data stages to route to next in a topology - it is invoked when the current data processing stage completes its processing. It can be a string, a function, an object, or an array of objects.

Source

The source object has a few variation in structure.
Source as an 'end-point' passively receiving stream data

Source as an 'end-point' passively receiving stream data is shown in an example as follow. The input stream data typically consists of an array of data tuples. The configuration deals with two levels of data processing: the custom functions specified at the source level may process data at the level of batch of tuple, or at the level of tuple at each call to the custom functions and the custom functions specified at the fields level process one field at each call to the custom functions.

source: {
  name: 'reboot-count',
  extract: null,
  normalize: null,
  parse: parseEscapedDoubleQuotedCSV(),
  validate: null,
  transform: null,
  fields: [
    'id',
    {name: 'timestamp', handlers: tw.epoch()},
    'status',
    {
      name: 'mac',
      handlers: [
        function(v) { return v.replace(/:/g,''); }, // remove colons;
        tw.required()
      ],
      policy: 'drop-tuple',
    },
    {name: 'us-snr', handlers: [function(v) { return v.replace(/[',"]/g,'');}, tw.number()]}
  ],
}

    name: an unique string identifies the stage within the engine. The output data from the stage is by default keyed off from this string.
    extract: a function extracts the required subset of data from the input data stream. Type: function. Optional.
        prototype: javascript function(data, context)
        arguments:
            data: the input data - a batch of tuples.
            context: the context of the data (see above).
        return: a subset of the input data in their original format.
        example:

         function(data, context) {
           return d.subset;
         };

    normalize: a function normalizes the data before parsing. Type: function. Optional.
        prototype: javascript function(data, context)
        arguments:
            data - the input data in their original format - the batch of tuples.
            context - the context of the data (see above).
        return: the normalized data.
        example:

      function(data, context) {
        return data.replace(/\;/g,`,); // normalize delimiter `;` to `,`
      };

    parse: a function for parsing a string into a tuple of data fields. Type: function. Optional.
        prototype: javascript function(data, context)
        arguments:
            data: the input data, at the tuple level
            context: context of the data (see above).
        return: array of strings (field values);
        example:

     function(data, context) {
       ...
       return parsedData;
     };

The system provides a set of internal parse functions for common data tuple formats. To use one of these internal parse functions, just assign the function to the parse field above, e.g. tw.parseCSV(). In these parse functions, spaces or tabs surrounding the separators are removed.

    tw.parseCharSeparatedValues('delimiter'): the data field values are separated by a single character to be specified in the delimiter parameter - no escape of the delimiter in the value is supported. Example: tw.parseCharSeparatedValues('|') for parsing 'filed1|field2a,field2b|field3'.
    tw.parseEscapedDoubleQuotedCSV(): the data field values are double-quoted strings separated by commas - the double quotation marks in field values are escaped by a double quotation mark. This is one variation of standard CSV format (RFC 4180). Tuple example: '"filed1","field2a""field2b""","field3"'
    tw.parseCSV(): the data field values are strings separated by commas - quotation marks are consider part of the values. This is another variation of the standard CSV format (RFC 4180). Tuple example: 'filed1,field2a"field2b",field3'
    tw.parseDoubleQuotedCSV(): the data field values are double-quoted strings separated by commas - the double-quotation mark escape in the field values is not supported. Tuple example: "filed1","field2a, field2b","field3"'
    tw.parseMixedDoubleQuotedCSV(): the data field values are strings separated by commas except for the case in which fields values contain commas will have to be double-quoted - the double-quotation mark escape in the field values is not supported. Tuple example: filed1,"field2a, field2b",field3'
    tw.parseSingleQuotedCSV(): the data field values are strings separated by commas - the single-quotation mark escape in the field values is not supported.
    tw.parseSparceOrTabSeparatedValues(): the data field values are strings separated by spaces or tabs - the space and tab escape in the field values is not supported.

    validate: a function validates the data (in JSON format) - the data unit will be dropped if it returns false. Type: function. Optional.
        prototype: javascript function(data, context)
        arguments:
            data - the input data tuple in JSON format after the parsing.
            context: context of the data (see above).
        return: Boolean. In case of false, the data unit will be dropped.
        example:

     function(data, context) {
       return (data.name & data.value) ? true : false;
     };

    transform: a function for transforming the data (in JSON format), including adding new fields. Type: function. Optional.
        prototype: javascript function(data, context)
        arguments: data - the input data tuple in JSON format;
            data - the input data in JSON format.
            context: context of the data (see above). context - see above;
        return: the transformed data in JSON format;
        example:

      function(data, context) {
        data.sum = data.part1 + data.part2;
        data.value += 100;
        return data;
      };

The order of the functions are executed is as follow: extract, normalize, parse, validate, and transform.
Data Field

A data field is an object specifying how a data tuple in the input stream is parsed. It contains the following:

    name: the name of the data field. Type: string. Required. It must be unique within the tuple.
    policy: specify how to handle the field in case of exception, allow values: use-default, drop-field and drop-tuple; optional with default to drop-field. This policy will be in effect in the case of any of the handlers described below return a null.
    default: the default value of the data field. Optional but required when a policy is specified with use-default.
    handlers: a function or an array of functions for providing custom processing on the data field value. Type: function. Optional. The functions are executed in the order they are specified in the function array.
        prototype: javascript function(value, context)
        arguments:
            value: the input value of the data field.
            context the context of the data (see above).
        return: a value that is appropriate to the field; null if error;
        example:

       function(value) {
         return value.replace(/\,/g,``); // remove commas
       };

The the jets framework provides a number of builtin normalize functions:

    tw.trim(): trims off the leading and trailing whitespaces from the value of the field.
    tw.epoch(): converts the value to UTC epoch value.
    tw.number(): converts the value to number.
    tw.string(): converts the value to string.
    tw.required(): indicates the field is required. The absent of a value for the field will enforce the policy.
    tw.range(min, max): validates the range for the value. Example: validate: range(0, 10).

If any of the function call return null (to indicate a failure), the policy will take effect.
Source as an 'end-point' actively making calls to external services

A source object example containing a service call to CASSANDRA is as follow:

{
  name: 'exchange-update',
  source: {
    service: {
      name: "exchangeUpdate",
      protocol: "cassandra",
      fields: ['datakey', 'data'],
      resource: "INSERT INTO pldt_dsl_geo_by_exchange (exchangekey, exchangedata) VALUES (?, ?)",
      binding: "metadataStore",
      metadata: "",
      cached: false
    },
  }
}

Another source object example containing a service call to HTTP is as follow:

{
  name: 'metric-update',
  source: {
    service: {
      name: "metricUpdate",
      protocol: "http",
      resource: "metrics", 
      method: "POST",
      binding: "metricUpdate",
      cached: false
    }
  },
  target: tw.done() // reply back to the calling process of this stream and reply back
}

    service: an object specified on-demand retrieving data from a service. Type: object. Optional.
        name: a string uniquely identifies the service within the data engine. Type: string. Required.
        protocol: a string specifies the protocol the service, currently supporting 'HTTP' or 'CASSANDRA'. Required.
        resource: a string specifies the resource (or part of it) of the service call. For HTTP, its part of the subparth. For CASSANDRA, it is the Cassandra Query Language (CQL) typically with substitute variables. Required.
        binding: a string identifies the service definition in the sec-config.json this service call is associated with. Required.
        fields: a string or an array of strings identifying the name(s) of the fields from the input data stream tuples of whose values are to be extracted to be used as the values of the substituent variables in the CQL queries.
        metadata: an object contains subobjects whose names are used to substitute variables in system resources when making outbound services calls/
        cached: a parameter specifies if the call results are to be cached locally. Type: Boolean. Optional with default to false.
        cacheTimeout: a parameter specifies the length of time in minute seconds before a cached data entry is expired
        timer: an set parameters defines a how to time-trigger a service call. Optional.
            hourly: a field specifies the minute of the hour at which the timer is fired. Optional.
            daily: a field specifies the time (hour:minute) of the day at which the timer is fired. Optional.
            every: a field specifies the time interval (in minutes) at which the timer is fired. Optional. Note: one of the above field must be present. If more than one fields are specified, it will take precedence in the order above.
        retries: the number of retries after a timer trigger service call fails.
        retryTimeout: the time interval between the two retries (see above). The functions, extract, normalize, parse, validate, and transform, discussed above are applicable to the outbound service call case as well.

Please note, a calling data stage to a data stage with a service call may need to use a field in its target to pass additional data into service call. In the following example, the metadata with the key of stream will be passed to the data stage of metric-update as a calling argument. In fact, the value of stream will be used by the service call to substitute the parameter of the same name in the service definition in the sec-config.json file discussed above.

  target: {
    inputKeys: ..., 
    transform: tw.sql("SELECT " + ...
    nextStage: {name: 'metric-update', metadata: {stream: 'input.pump-kpi'}}
  }

Target

The target field can take one of a few structures: In case of a target being assigned to an string, the string should be the name of the next stage. In case of a target being assigned to an object, it takes the following form:

      target: {
        inputDataKeys: ['input.reboot-count'], // can be a single string or an array of strings
        transform: {sql: "SELECT mac FROM ?"},
        postProc: function(data, context) { /* manipulate data and return the result back */ }
        outputDataKey: 'mac',
        nextStages: ['accounts-by-mac-query'] // can be a single string or an array of strings
      }

    inputDataKeys: a string or an array of strings, each being a data key identifying a batch of data tuples created from the previous data stage and they are to be used for the transform step in the target. In the case of SQL transformation, the sequence and number of the input data keys must match the substitute variables in the SQL statement or query (e.g. the '?' marks). Optional if the only data key required is the output from the current data stage (from the source section otherwise required.
    transform: an object specifying the transformation. Currently only SQL transformation is supported. Optional - however, it is required if there are more than one inputDataKeys are specified above.
        the name of the object: the type of the transformation - only tw.sql() is supported at this time.
        the value of the object: the specification of the transformation, e.g. a SQL query with substitute variables.
    postProc: a function for customized processing the output from the transform. Optional.
        arguement:
            data: the transform output in JSON format as input into this function.
            context: the context of the data in JSON format - see above.
        return: an data in JSON format expected as input in the next data processing stage.
    outputDataKey: a string as the key to the output data in JSON format as expected by the next stage of processing. General format is as

       {key: outputDataKey, values: [{outputDataKey: value}]}

If not specified, the name of the current data stage will be used as the data key for the output of the target.

    nextStages: a string or an array of strings, with the string identifying the next data processing stages. In the case of an array of strings, the same data set will be fed into each of the data processing stages identified by the strings as a fanout. In case of a function assigned to target (advanced):

    function(context) {
      if (!context.asserStatus('success')) return;
      if (!context.assertData('dataKey')) return;
      context.feed(context.getData('myData'), 'metadata'); // trigger the next data processing stage
      /* or to end the processing
      context.end('error message', data);
      */
      /* to successfully complete the processing
      context.end(null, null);
      */
    }

    arguments:
        context: the context of the data stream (see above).
    return: none.

Fan-out and join in Target

A target can support 'faning-out' its data stream output into multiple stages and is capable of joining the processing when all the fan-outs complete their processing. The syntax for this capability is as follow:

var engineConfig = {
  name: "metrics",
  topology: [
    {
      name: 'input.metrics',
      source: {
        ...
      },
      target: [
        // first target
        {
          inputKeys: 'input.metrics',
          transform: function(inputDataArr) {
            ... 
          },
          nextStage: {name: 'metric-update', metadata: {stream: 'input.gator-metrics'}}
        },
        // second target
        {
          inputKeys: 'input.metrics',
          transform: function(inputDataArr) {
            ...
          },
          nextStage: {name: 'metric-update', metadata: {stream: 'input.vm-metrics'}}
        },
        // third taget
        {
          inputKeys: 'input.metrics',
          transform: function(inputDataArr) {
            ...
          },
          nextStage: {name: 'metric-update', metadata: {stream: 'input.vm-disk-metrics'}}
        }
      ],
      join: {
        nextStage: tw.done()
      }
    },
    {
      name: 'metric-update',
      source: {
        service: {
          name: "metricUpdate",
          protocol: "http",
          resource: "metrics",
          method: "POST",
          binding: "metricUpdate",
        }
      },
      target: {
        postProc: function(data, context, brantext) {
          var rec = {};
          rec[context.metadata.stream] = data[0];
          return rec;
        },
        nextStage: tw.joining()
      }
    }
  ]
};

In this example, the stage, 'input.metric', fans-out its output into three targets (actually calling the same stage, 'metric-update', three times, each time with a different set of data). The stage performing the fan-outs also provides a join object to collect the processing after each of the fanning-out stage completes its processing. Each of the fanned-out stages have to call a built-in function, tw.joining(), in its target to facilitate the join.
Additional helper functions

There are two additional function hooks are available within the source and target specifications:

    initialization: if a function is specified, it will be invoked before any processing in the source or target processing flow.
    finalized: if a function is specified, it will be invoked as the last step in the source or target processing flow.

For example, to print the stream data (array of tuples) before and after the processing flow in a source in the console for debugging purpose:

source: {
  initialize: tw.log(), // print the input data stream into the *source* before invoking the outbound service call
  service{
    name: "exchangeUpdate",
    protocol: "cassandra",
    fields: ['datakey', 'data'],
    resource: "INSERT INTO pldt_dsl_geo_by_exchange (exchangekey, exchangedata) VALUES (?, ?)",
    binding: "metadataStore",
    metadata: "",
    cached: false
  },
  transform: function(data, context) {...},
  finalize: tw.log() // print the output data stream after all the processing in the *source*
}
