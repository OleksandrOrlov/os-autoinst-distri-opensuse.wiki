
## UI Framework Layers

* Test Module
* Controller
* Page
* (Optional) Page Element
* (Optional) Validation Test Module

### 1. Test Module
Test Module is a layer that contains test scenario steps that need to be
executed on the system under test.

#### Access to os-autoinst testapi
The main idea is the Test module is not allowed to use os-autoinst
_testapi_ directly. It uses methods, provided by [Controller] layer
instead. This allows to hide the details of the UI structure and operate
with the business logic the system provides.

#### Access to another framework layers
Test Module is able to interact only with the Controller layer.

### 2. Controller
Controller is a layer that provides methods to interact with the system
under test in business terms.

#### Access to os-autoinst testapi
Ideally, it should not use the os-autoinst _testapi_ directly. The only
exception might be the functions for accessing and managing openQA (e.g.
_get_var(), check_var(), record_soft_failure()_), but not the system
under test (e.g. _send_keys(), assert_screen()_ etc.)

<details> 
  <summary><b><i><u>Example of accessing Page layer from Test Module</u></i></b></summary>
<p>  
`get_var` in combination with `record_soft_failure` to just report the
issue to openQA is ok, but using `get_var` to change the flow in a
step definition should be considered as a trick and, probably, the
step definition should be divided into several ones).
</p>
</details>

#### Access to another framework layers
It knows only about [Pages] and hides the complexity of manipulating
with them from the [Test Module] layer.

However, it also provides access to the pages directly through the
getters. This compromising solution was added for the cases when rare
actions should be made.

<details> 
  <summary><b>Example of using access to Page from Test Module</b></summary>
  
For instance, there might be a test, that should create an encrypted
partition. Positive case may use something like:

```perl5
sub create_encrypted_partition {
    my ($self) = @_;
    $self->get_partitioning_scheme_page()->select_enable_disk_encryption_checkbox();
    $self->get_partitioning_scheme_page()->enter_password();
    $self->get_partitioning_scheme_page()->enter_password_confirmation();
    $self->get_partitioning_scheme_page()->press_next();
}
```
Then it could be called in all the [Test Modules], where the encrypted
partition need to be created.  
```perl5
sub run {
    my $partitioner = $testapi::distri->get_partitioner();
    $partitioner->create_encrypted_partition();
}    
``` 
But in case if need to verify some negative cases, like when blank
password is not accepted or prompt on too short password appeared, the
method cannot be used as after entering the password the test should
verify the system condition. For this rare cases the access to the pages
through [Controller] is provided. Then [Test Module] code may look like:
```perl5
sub run {
    my $partitioner = $testapi::distri->get_partitioner();
    $paritioner->get_partitioning_scheme_page()->select_enable_disk_encryption_checkbox();
    $partitioner->get_partitioning_scheme_page()->enter_password('');
    #here assertion for prompt on blank password is performed.
}
```
</details>

### 3. Page
Page layer introduces access methods to the elements of the pages. These
methods are available for all the top layers: [Controller] and [Test
module].