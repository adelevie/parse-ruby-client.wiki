To point this gem to your own parse server, just insert these lines

    Parse::Protocol.instance_eval {remove_const :HOST} if defined?(Parse::Protocol::HOST)
    Parse::Protocol.const_set(:HOST, 'hosted-parse-server.com')