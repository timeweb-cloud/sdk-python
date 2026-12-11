# timeweb_cloud_api.ContainerRegistryApi

All URIs are relative to *https://api.timeweb.cloud*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_registry**](ContainerRegistryApi.md#create_registry) | **POST** /api/v1/container-registry | Создание реестра
[**delete_registry**](ContainerRegistryApi.md#delete_registry) | **DELETE** /api/v1/container-registry/{registry_id} | Удаление реестра
[**get_registries**](ContainerRegistryApi.md#get_registries) | **GET** /api/v1/container-registry | Получение списка реестров контейнеров
[**get_registry**](ContainerRegistryApi.md#get_registry) | **GET** /api/v1/container-registry/{registry_id} | Получение информации о реестре
[**get_registry_gc_scan_report**](ContainerRegistryApi.md#get_registry_gc_scan_report) | **GET** /api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report | Скачивание текстового отчёта сканирования реестра
[**get_registry_gc_scans**](ContainerRegistryApi.md#get_registry_gc_scans) | **GET** /api/v1/container-registry/{registry_id}/gc-scans | Получение истории сканирований реестра
[**get_registry_presets**](ContainerRegistryApi.md#get_registry_presets) | **GET** /api/v1/container-registry/presets | Получение списка тарифов
[**get_registry_repositories**](ContainerRegistryApi.md#get_registry_repositories) | **GET** /api/v1/container-registry/{registry_id}/repositories | Получение списка репозиториев
[**get_registry_repositories_tags**](ContainerRegistryApi.md#get_registry_repositories_tags) | **GET** /api/v1/container-registry/{registry_id}/repositories/tags | Получение списка репозиториев и их тегов
[**get_registry_retention_rules**](ContainerRegistryApi.md#get_registry_retention_rules) | **GET** /api/v1/container-registry/{registry_id}/retention-rules | Получение правил политики удаления образов
[**start_registry_gc_scan**](ContainerRegistryApi.md#start_registry_gc_scan) | **POST** /api/v1/container-registry/{registry_id}/gc-scans | Запуск ручного сканирования реестра
[**update_registry**](ContainerRegistryApi.md#update_registry) | **PATCH** /api/v1/container-registry/{registry_id} | Обновление информации о реестре
[**update_registry_retention_rules**](ContainerRegistryApi.md#update_registry_retention_rules) | **PUT** /api/v1/container-registry/{registry_id}/retention-rules | Сохранение правил политики удаления образов


# **create_registry**
> RegistryResponse create_registry(registry_in)

Создание реестра

Чтобы создать реестр, отправьте POST-запрос на `/api/v1/container-registry`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.registry_in import RegistryIn
from timeweb_cloud_api.models.registry_response import RegistryResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_in = timeweb_cloud_api.RegistryIn() # RegistryIn | 

    try:
        # Создание реестра
        api_response = api_instance.create_registry(registry_in)
        print("The response of ContainerRegistryApi->create_registry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->create_registry: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_in** | [**RegistryIn**](RegistryIn.md)|  | 

### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Информация о реестре |  -  |
**400** |  |  -  |
**401** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_registry**
> delete_registry(registry_id)

Удаление реестра

Чтобы удалить реестр, отправьте DELETE-запрос в `/api/v1/container-registry/{registry_id}`

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = None # object | ID реестра

    try:
        # Удаление реестра
        api_instance.delete_registry(registry_id)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->delete_registry: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра | 

### Return type

void (empty response body)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Реестр удален |  -  |
**400** |  |  -  |
**401** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registries**
> RegistriesResponse get_registries()

Получение списка реестров контейнеров

Чтобы получить список реестров, отправьте GET-запрос на `/api/v1/container-registry`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.registries_response import RegistriesResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)

    try:
        # Получение списка реестров контейнеров
        api_response = api_instance.get_registries()
        print("The response of ContainerRegistryApi->get_registries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registries: %s\n" % e)
```


### Parameters
This endpoint does not need any parameter.

### Return type

[**RegistriesResponse**](RegistriesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список реестров |  -  |
**400** |  |  -  |
**401** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry**
> RegistryResponse get_registry(registry_id)

Получение информации о реестре

Чтобы получить информацию о реестре, отправьте GET-запрос в `/api/v1/container-registry/{registry_id}`

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.registry_response import RegistryResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = None # object | ID реестра

    try:
        # Получение информации о реестре
        api_response = api_instance.get_registry(registry_id)
        print("The response of ContainerRegistryApi->get_registry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра | 

### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Информация о реестре |  -  |
**400** |  |  -  |
**401** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_gc_scan_report**
> object get_registry_gc_scan_report(registry_id, scan_id, lang=lang, tz=tz)

Скачивание текстового отчёта сканирования реестра

Чтобы скачать `.txt`-отчёт по выбранному сканированию с перечнем тегов к удалению, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров
    scan_id = 1 # object | ID сканирования
    lang = RU # object | Язык отчёта (optional)
    tz = Europe/Moscow # object | IANA-таймзона для форматирования даты в отчёте (optional)

    try:
        # Скачивание текстового отчёта сканирования реестра
        api_response = api_instance.get_registry_gc_scan_report(registry_id, scan_id, lang=lang, tz=tz)
        print("The response of ContainerRegistryApi->get_registry_gc_scan_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_gc_scan_report: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 
 **scan_id** | [**object**](.md)| ID сканирования | 
 **lang** | [**object**](.md)| Язык отчёта | [optional] 
 **tz** | [**object**](.md)| IANA-таймзона для форматирования даты в отчёте | [optional] 

### Return type

**object**

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | TXT-файл отчёта сканирования реестра |  * Content-Type - MIME-тип файла <br>  * Content-Disposition - &#x60;attachment&#x60; с именем файла отчёта <br>  * Content-Length - Размер файла в байтах <br>  |
**400** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_gc_scans**
> GcScansListResponse get_registry_gc_scans(registry_id, limit=limit, offset=offset)

Получение истории сканирований реестра

Чтобы получить пагинированный список завершённых ручных сканирований реестра контейнеров и флаг текущего выполнения `is_running`, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.gc_scans_list_response import GcScansListResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров
    limit = 10 # object | Размер страницы (optional)
    offset = 0 # object | Смещение страницы (optional)

    try:
        # Получение истории сканирований реестра
        api_response = api_instance.get_registry_gc_scans(registry_id, limit=limit, offset=offset)
        print("The response of ContainerRegistryApi->get_registry_gc_scans:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_gc_scans: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 
 **limit** | [**object**](.md)| Размер страницы | [optional] 
 **offset** | [**object**](.md)| Смещение страницы | [optional] 

### Return type

[**GcScansListResponse**](GcScansListResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список завершённых сканирований и статус текущего прогона |  -  |
**400** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_presets**
> SchemasPresetsResponse get_registry_presets()

Получение списка тарифов

Чтобы получить список тарифов, отправьте GET-запрос в `/api/v1/container-registry/presets`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.schemas_presets_response import SchemasPresetsResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)

    try:
        # Получение списка тарифов
        api_response = api_instance.get_registry_presets()
        print("The response of ContainerRegistryApi->get_registry_presets:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_presets: %s\n" % e)
```


### Parameters
This endpoint does not need any parameter.

### Return type

[**SchemasPresetsResponse**](SchemasPresetsResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список тарифов |  -  |
**400** |  |  -  |
**401** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_repositories**
> RepositoriesResponse get_registry_repositories(registry_id)

Получение списка репозиториев

Чтобы получить список репозиториев, отправьте GET-запрос в `/api/v1/container-registry/{registry_id}/repositories`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.repositories_response import RepositoriesResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = None # object | ID реестра

    try:
        # Получение списка репозиториев
        api_response = api_instance.get_registry_repositories(registry_id)
        print("The response of ContainerRegistryApi->get_registry_repositories:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_repositories: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра | 

### Return type

[**RepositoriesResponse**](RepositoriesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список репозиториев |  -  |
**400** |  |  -  |
**401** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_repositories_tags**
> RepositoriesTagsResponse get_registry_repositories_tags(registry_id)

Получение списка репозиториев и их тегов

Чтобы получить облегчённый список репозиториев и имён их тегов без метаданных манифестов, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/repositories/tags`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.repositories_tags_response import RepositoriesTagsResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров

    try:
        # Получение списка репозиториев и их тегов
        api_response = api_instance.get_registry_repositories_tags(registry_id)
        print("The response of ContainerRegistryApi->get_registry_repositories_tags:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_repositories_tags: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 

### Return type

[**RepositoriesTagsResponse**](RepositoriesTagsResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список репозиториев и их тегов |  -  |
**400** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |
**502** | Ошибка получения списка репозиториев или тегов из реестра |  -  |
**504** | Превышено время ожидания ответа от реестра |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_registry_retention_rules**
> RetentionRulesListResponse get_registry_retention_rules(registry_id)

Получение правил политики удаления образов

Чтобы получить список правил политики удаления (GC) реестра контейнеров, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/retention-rules`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.retention_rules_list_response import RetentionRulesListResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров

    try:
        # Получение правил политики удаления образов
        api_response = api_instance.get_registry_retention_rules(registry_id)
        print("The response of ContainerRegistryApi->get_registry_retention_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->get_registry_retention_rules: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 

### Return type

[**RetentionRulesListResponse**](RetentionRulesListResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Список правил политики удаления |  -  |
**400** |  |  -  |
**401** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **start_registry_gc_scan**
> StartGcScanResponse start_registry_gc_scan(registry_id)

Запуск ручного сканирования реестра

Чтобы асинхронно запустить пробное (`dry-run`) сканирование реестра без удаления образов, отправьте POST-запрос на `/api/v1/container-registry/{registry_id}/gc-scans`. Статус завершения можно отслеживать через GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans` по полю `is_running`.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.start_gc_scan_response import StartGcScanResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров

    try:
        # Запуск ручного сканирования реестра
        api_response = api_instance.start_registry_gc_scan(registry_id)
        print("The response of ContainerRegistryApi->start_registry_gc_scan:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->start_registry_gc_scan: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 

### Return type

[**StartGcScanResponse**](StartGcScanResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**202** | Сканирование запущено |  -  |
**400** |  |  -  |
**401** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**409** | Реестр не в статусе started или сканирование уже выполняется |  -  |
**429** |  |  -  |
**500** |  |  -  |
**502** | Ошибка запуска сканирования |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_registry**
> RegistryResponse update_registry(registry_id, registry_edit)

Обновление информации о реестре

Чтобы обновить информацию о реестре, отправьте PATCH-запрос в `/api/v1/container-registry/{registry_id}`

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.registry_edit import RegistryEdit
from timeweb_cloud_api.models.registry_response import RegistryResponse
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = None # object | ID реестра
    registry_edit = timeweb_cloud_api.RegistryEdit() # RegistryEdit | 

    try:
        # Обновление информации о реестре
        api_response = api_instance.update_registry(registry_id, registry_edit)
        print("The response of ContainerRegistryApi->update_registry:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->update_registry: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра | 
 **registry_edit** | [**RegistryEdit**](RegistryEdit.md)|  | 

### Return type

[**RegistryResponse**](RegistryResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Информация о реестре |  -  |
**400** |  |  -  |
**401** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**429** |  |  -  |
**500** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_registry_retention_rules**
> RetentionRulesResponse update_registry_retention_rules(registry_id, update_retention_rules_in)

Сохранение правил политики удаления образов

Чтобы полностью обновить правила политики удаления (GC) реестра контейнеров, отправьте PUT-запрос на `/api/v1/container-registry/{registry_id}/retention-rules`. Передача пустого массива `rules: []` удаляет все правила.

### Example

* Bearer (JWT) Authentication (Bearer):
```python
import time
import os
import timeweb_cloud_api
from timeweb_cloud_api.models.retention_rules_response import RetentionRulesResponse
from timeweb_cloud_api.models.update_retention_rules_in import UpdateRetentionRulesIn
from timeweb_cloud_api.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://api.timeweb.cloud
# See configuration.py for a list of all supported configuration parameters.
configuration = timeweb_cloud_api.Configuration(
    host = "https://api.timeweb.cloud"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): Bearer
configuration = timeweb_cloud_api.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with timeweb_cloud_api.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = timeweb_cloud_api.ContainerRegistryApi(api_client)
    registry_id = 1 # object | ID реестра контейнеров
    update_retention_rules_in = timeweb_cloud_api.UpdateRetentionRulesIn() # UpdateRetentionRulesIn | 

    try:
        # Сохранение правил политики удаления образов
        api_response = api_instance.update_registry_retention_rules(registry_id, update_retention_rules_in)
        print("The response of ContainerRegistryApi->update_registry_retention_rules:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContainerRegistryApi->update_registry_retention_rules: %s\n" % e)
```


### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **registry_id** | [**object**](.md)| ID реестра контейнеров | 
 **update_retention_rules_in** | [**UpdateRetentionRulesIn**](UpdateRetentionRulesIn.md)|  | 

### Return type

[**RetentionRulesResponse**](RetentionRulesResponse.md)

### Authorization

[Bearer](../README.md#Bearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Обновлённый список правил политики удаления |  -  |
**400** |  |  -  |
**401** |  |  -  |
**403** |  |  -  |
**404** |  |  -  |
**409** | Конфликт правил, реестр не запущен или уже выполняется синхронизация политик |  -  |
**429** |  |  -  |
**500** |  |  -  |
**502** | Ошибка синхронизации политик удаления |  -  |
**504** | Превышено время ожидания синхронизации политик удаления |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

