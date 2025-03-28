# Defining a Service Interface
```java
public interface SampleService {

    /**
     * Creates a sample and stores it in the database.
     * @param sampleDTO the data used to create the sample
     * @return the created sample
     */
    SampleEntity create(SampleDTO sampleDTO);

    ...
}
```

<br>

# Creating a Versioned Service Class Implementing an Interface
```java
@Service("v1")
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class SampleServiceV1 implements SampleService {

    private final SampleRepository sampleRepository;

    @Override
    @Transactional
    public SampleEntity create(SampleDTO sampleDTO) {
        SampleEntity sample = SampleStructMapper.INSTANCE.toEntity(sampleDTO);
        sampleRepository.save(sample);
        return sample;
    }

    ...
}
```

<br>

# Using in Another Class
This section covers different ways to inject a specific service implementation in controllers or another service.

## 1️⃣ Constructor + @Autowired + @Qualifier
```java
@RestController
public class SampleController {

    private final SampleService sampleService;

    @Autowired
    public SampleController(@Qualifier("v1") SampleService sampleService) {
        this.sampleService = sampleService;
    }

    ...
}
```

## 2️⃣ @RequiredArgsConstructor + @Qualifier - Matching Variable Names
When using @RequiredArgsConstructor with @Qualifier, the injected bean should match the variable name.

```java
@RestController
@RequiredArgsConstructor
public class SampleController {

    @Qualifier("v1")
    private final SampleService sampleService;

    ...
}
```

<br>

# Other Ways
## Using @Primary
```java
@Primary 
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class SampleServiceV1 implements SampleService {

    private final SampleRepository sampleRepository;

    @Override
    @Transactional
    public SampleEntity create(SampleDTO sampleDTO) {
        SampleEntity sample = SampleStructMapper.INSTANCE.toEntity(sampleDTO);
        sampleRepository.save(sample);
        return sample;
    }

    ...
}
```


