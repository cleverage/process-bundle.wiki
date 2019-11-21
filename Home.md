# Introduction

This bundle allows to configure series of tasks to be performed on a certain order.
Basically, it will greatly ease the configuration of import and exports but can do much more.

# Index

- [[Quickstart]]
- [[Task types]]
- [[Custom tasks and development|Custom tasks]]
- [Advanced worklow]
- [Good practices]
- [Testing]
- Cookbooks
    - [Common Setup]
    - [Transformations]
    - [Flow manipulation]
    - [Dummy tasks]
    - [Debugging]
    - [Logging]
    - [Subprocess]
    - [File manipulation]
    - [Direct call (in controller)]
- Reference
    - [Process definition]
    - [Task definition]
    - [Generic transformers definition]
      - Basic and debug
        - [[ConstantOutputTask]]
        - [[ConstantIterableOutputTask]]
        - [[DebugTask]]
        - [[DieTask]]
        - [[DummyTask]]
        - [ErrorForwarderTask]
        - [[EventDispatcherTask]]
        - [MemInfoDumpTask]
      - Data manipulation and transformations
        - [[DenormalizerTask]]
        - [[NormalizerTask]]
        - [[PropertyGetterTask]]
        - [[PropertySetterTask]]
        - [[TransformerTask]]
      - File/CSV
        - [[CsvReaderTask]]
        - [[CsvWriterTask]]
      - Flow manipulation
        - [AggregateIterableTask]
        - [InputAggregatorTask]
        - [InputIteratorTask]
    - Transformers
        - [ArrayFilterTransformer]
        - [MappingTransformer]
        - [RulesTransformer]
- Examples
    - [Simple ETL]
- [Roadmap and versions]
