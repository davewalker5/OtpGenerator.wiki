The following table summarises the application configuration settings in the appsettings.json file:

| Section             | Key                      | Purpose                                                                    |
| ------------------- | ------------------------ | -------------------------------------------------------------------------- |
| ApplicationSettings | DatabasePath             | Path and name of the encrypted data file used to store service definitions |
| ApplicationSettings | KeyGenerationParallelism | Degree of Parallelism for Argon2 during encryption key generation          |
| ApplicationSettings | KeyGenerationMemory      | Memory size in bytes for Argon2 during encryption key generation           |
| ApplicationSettings | KeyGenerationIterations  | Number of iterations for Argon2 during encryption key generation           |
| ApplicationSettings | DummyServiceName         | Service name prefix for synthesised service definitions for "dummy" mode   |
| ApplicationSettings | DummyServiceAccount      | Account name for synthesised service definitions for "dummy" mode          |
| ApplicationSettings | NumberOfDummyServices    | Number of services to generate in "dummy" mode                             |
