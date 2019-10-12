On a typical monolithic project we have the logic layer calling different repositories to persist some data, this logic layer is also referred as Service layer. As an example lets consider this monolithic project, that models a simple use case of a Pet Owner managing his Pet, in which we can create an Owner and assign a new Pet to him.  

**Monolithic example**
```
@Service
public class OwnerService {

  @Autowired
  private OwnerRepository ownerRepository;

  @Autowired
  private PetRepository petRepository;

  public void saveOwnerWithPet(Owner owner, Pet pet) {
    pet.setOwner(owner);
    ownerRepository.save(owner);
    petRepository.save(pet);
  }
}
```

```
public interface PetRepository extends CrudRepository<Pet, Long> {

  List<Pet> findByOwner(Owner owner);
}
```

```
public interface OwnerRepository extends CrudRepository<Owner, Long> {
}
```

Now lets consider migrating the above code to Microservices using the **FrontierAPI**.

**Owner Microservice**
```
@Service
public class OwnerService {

  @Autowired
  private OwnerRepository ownerRepository;

  @Autowired
  private PetRepository petRepository;

  public void saveOwnerWithPet(Owner owner, Pet pet) {
    pet.setOwner(owner);
    ownerRepository.save(owner);
    petRepository.save(pet);
  }
}
```

```
@FrontierConsumerRepository(entity=Pet.class)
public interface PetRepository {
  /* Spring supports CrudRepository, PagingAndSortingRepository, JpaRepository implementations.
  * FrontierAPI has no plan on supporting such implementations, so all Spring repository implementations must be defined here.
  */
  void save(Pet pet);

  List<Pet> findByOwner(Owner owner);
}
```

```
public interface OwnerRepository extends CrudRepository<Owner, Long> {
}
```

**Pet Microservice**
```
@FrontierProviderRepository
public interface PetRepository extends CrudRepository<Pet, Long> {

  @FrontierProperties(guarantee="synchronous", isCacheable=false, maskedFaults=false)
  List<Pet> findByOwner(Owner owner);
}
```

Here what's happening behind the curtain is the annotation for the **Consumer** and **Provider**.

### Provider
The annotation will be caught by Spring BeanPostProcessor in run time, making the expression inside the annotation not compile time safe. After being caught by the BeanPostProcessor, the class will be consumed following several phases, namely:
1. Register phase
2. Wake phase

#### Register phase

* Class canonical path
* Methods (name, return Type, variables type)
* Annotation attributes: Guarantee, isCacheable and maskedFaults

That data will be serialized into a json and a PUT request will be sent to the Frontier API. There, the sent data will be stored in Frontier's database. 
