## RestClient.cs

    using System;
    using System.Collections.Generic;
    using System.Net.Http;
    using System.Net.Http.Formatting;
    using System.Threading.Tasks;
    using log4net;
    
    namespace HttpUtility
    {
        public abstract class RestClient
        {
            protected readonly string BaseUri;
            protected readonly ILog Logger;
    
            protected RestClient(String baseUri, ILog logger)
            {
                BaseUri = baseUri;
                Logger = logger;
            }

            protected async Task<String> PostAsync(Uri uri)
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.PostAsync(uri, null))
                    {
                        Logger.DebugFormat("POST - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }
    
            protected async Task<String> PostAsync<T>(Uri uri, T model) where T : class
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.PostAsync(uri, model, new JsonMediaTypeFormatter()))
                    {
                        Logger.DebugFormat("POST - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }
    
            protected async Task<String> PutAsync<T>(Uri uri, T model) where T : class
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.PutAsync(uri, model, new JsonMediaTypeFormatter()))
                    {
                        Logger.DebugFormat("PUT - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }

            protected async Task<String> PutAsync(Uri uri)
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.PutAsync(uri, null))
                    {
                        Logger.DebugFormat("PUT - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }

            protected async Task<String> DeleteAsync(Uri uri)
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.DeleteAsync(uri))
                    {
                        Logger.DebugFormat("DELETE - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }

            protected async Task<String> GetAsync(Uri uri)
            {
                using (var httpClient = new HttpClient())
                {
                    using (var response = await httpClient.SendAsync(requestMessage))
                    {
                        Logger.DebugFormat("GET - uri: {0} - status code: {1} - reason: {2}", uri, response.StatusCode, response.ReasonPhrase);
                        string content = await response.Content.ReadAsStringAsync();
                        if (!response.IsSuccessStatusCode)
                        {
                            throw new RestClientException(uri, response.StatusCode, content);
                        }
                        return content;
                    }
                }
            }
        }
    }

## RestClientException.cs

    using System;
    using System.Net;
    
    namespace Http.Utility
    {
        public class RestClientException : Exception
        {
            public RestClientException(Uri requestedUri, HttpStatusCode statusCode, String content)
                : base(content)
            {
                RequestedUri = requestedUri;
                StatusCode = statusCode;
            }
    
            public Uri RequestedUri { get; private set; }
    
            public HttpStatusCode StatusCode { get; private set; }
        }
    }