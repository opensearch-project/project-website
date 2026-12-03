---
layout: post
title: "Search images and video by description using Amazon Nova Multimodal Embeddings in OpenSearch"
authors:
    - nathhjo
date: 2026-11-24
categories:
  - technical-posts
meta_keywords: OpenSearch, Amazon Nova Multimodal Embeddings, multimodal search, video search, image search, audio embeddings, cross-modal search, neural query, Amazon Bedrock, vector search
meta_description: Learn how Amazon Nova Multimodal Embeddings lets OpenSearch embed text, images, video, and audio in one vector space, and how to search video and images using a text description.
excerpt: Use Amazon Nova Multimodal Embeddings in OpenSearch to search video and images by text description, with no captions or tags required.
---

OpenSearch supports the Amazon Nova Multimodal Embeddings model on Amazon Bedrock. The Nova Multimodal Embeddings model embeds text, document images, images, video, and audio into a single semantic space. Because every content type shares the same vector space, you can compare a text description directly with a video or an image. As a result, you can search media by its content, even when the media has no captions, tags, or other text.

Previously, multimodal search in OpenSearch supported text and images. The Nova Multimodal Embeddings model adds video and audio, which you can index and search using the same ingest pipelines and `neural` queries that you use for semantic search.

In this post, we'll show you how to search a small stock media library by describing the content that you need.

## Searching stock footage by description

For this example, we created an index containing nine royalty-free files from free stock media libraries: four short videos (hot air balloons at sunrise, fireworks at night, waves on a beach, and night traffic) and five images (two hot air balloon photos, a decorated tree, a beach, and an empty street at night). Each document stores only a file name and the embeddings that the Nova Multimodal Embeddings model generated from the media. There are no descriptions or tags, so every match is based on the content of the video or image. For the sources of these files, see [Media credits](#media-credits).

The setup uses one Nova Multimodal Embeddings model for each modality and an ingest pipeline that contains one `text_embedding` processor for each media field:

```json
PUT /_ingest/pipeline/stock-media-pipeline
{
  "processors": [
    { "text_embedding": { "model_id": "your_video_model_id", "field_map": { "video": "video_embedding" } } },
    { "text_embedding": { "model_id": "your_image_model_id", "field_map": { "image": "image_embedding" } } },
    { "remove": { "field": ["video", "image"], "ignore_missing": true } }
  ]
}
```

When you index a document containing a Base64-encoded `video` or `image` field, the pipeline generates the embedding and then removes the original media. For the complete setup, including the model connectors and the index mapping, see [Multimodal search using Amazon Nova Multimodal Embeddings](https://docs.opensearch.org/latest/tutorials/vector-search/semantic-search/multimodal-search-nova/).

### Search videos using text

The following query searches the video embeddings using a text description. The `model_id` is the ID of a text query model configured for video retrieval:

```json
GET /stock-media/_search
{
  "size": 3,
  "_source": ["file"],
  "query": {
    "neural": {
      "video_embedding": {
        "query_text": "fireworks lighting up the night sky",
        "model_id": "your_text_to_video_query_model_id",
        "k": 3
      }
    }
  }
}
```

The query searches only the video embeddings, so the file names that describe the content don't affect the ranking. The fireworks video is the top result:

```json
"hits": [
  { "_id": "fireworks_night", "_score": 0.50169575, "_source": { "file": "fireworks_night.mp4" } },
  { "_id": "night_traffic_aerial", "_score": 0.38513654, "_source": { "file": "night_traffic_aerial.mp4" } },
  { "_id": "balloons_sunrise", "_score": 0.38390508, "_source": { "file": "balloons_sunrise.mp4" } }
]
```

### Search images using text

You can use the same approach to search images. Searching the `image_embedding` field for "hot air balloon in the sky" returns both balloon photos as the top two results, and searching for "a quiet road at night" returns the empty street photo first. To search using an image, video, or audio file instead of text, pass the Base64-encoded file in `query_text` and use a query model for that modality.

## Choosing an embedding purpose

Each request to the Nova Multimodal Embeddings model includes an embedding purpose (`embeddingPurpose`), which specifies how the embedding is used. For search, the `GENERIC_INDEX` purpose produces embeddings optimized for indexing, and each retrieval purpose produces embeddings optimized for queries that search a specific content type:

| Content | Embedding purpose |
| :--- | :--- |
| Content that you index (any modality) | `GENERIC_INDEX` |
| Queries that search text | `TEXT_RETRIEVAL` |
| Queries that search images | `IMAGE_RETRIEVAL` |
| Queries that search document images | `DOCUMENT_RETRIEVAL` |
| Queries that search video | `VIDEO_RETRIEVAL` |
| Queries that search audio | `AUDIO_RETRIEVAL` |
| Queries that search a field containing mixed modalities | `GENERIC_RETRIEVAL` |

A `neural` query calls its model with the parameters configured in the model's connector, so you can't change the purpose for each request. To use a retrieval purpose for queries, register a separate query model that has the same connector settings except for `embeddingPurpose`. In the preceding example, `your_text_to_video_query_model_id` is a text model that uses `VIDEO_RETRIEVAL`.

The unified connector (OpenSearch 3.5 and later) uses `GENERIC_INDEX` for every request, so it also requires a separate query model for each retrieval purpose. Because a unified model accepts every content type, one query model for each purpose is enough. For example, a single `VIDEO_RETRIEVAL` model can search video embeddings using either a text query or an image query.

We compared the query models with the indexing models on our nine files. Both returned the correct file first for every query. The query models consistently produced a wider gap between the correct result and the next result. For the fireworks query, the top two scores were 0.502 and 0.385 using `VIDEO_RETRIEVAL`, compared with 0.426 and 0.375 using `GENERIC_INDEX`. In a library this size, reusing the indexing models returned the same top results. In larger libraries with more similar content, the wider gap might help separate close matches.

## Requirements and limitations

Consider the following when you configure the Nova Multimodal Embeddings model in OpenSearch:

- **Connector options**: In OpenSearch 3.5 and later, you can use a single unified connector. In ingest pipelines and `neural` queries, the unified connector detects the content type from a JSON wrapper in the input value, such as `{"image": "<Base64-encoded image>"}`, and treats any other value as text. In earlier versions, create a connector for each modality that you use. The example in this post uses connectors for individual modalities.
- **Media queries use `query_text`**: The connectors for individual modalities don't support the `query_image` field. Pass Base64-encoded media in `query_text` instead.
- **One format per connector**: Each connector specifies one image, video, or audio format. Convert your media to a single format or create a model for each format.
- **Input limits**: Synchronous requests accept up to 30 seconds of video or audio and up to 25 MB of inline content after Base64 encoding. Split longer files before ingestion.
- **Versions**: Support for the Nova Multimodal Embeddings model is available in OpenSearch 3.3 and later and in Amazon OpenSearch Service 2.17 and later. On Amazon OpenSearch Service, the `audio_embedding` preprocessing function requires version 3.3 or later. For earlier versions, see [Using Amazon OpenSearch Service](https://docs.opensearch.org/latest/tutorials/vector-search/semantic-search/multimodal-search-nova/#using-amazon-opensearch-service).

## Next steps

- To configure multimodal search using the Nova Multimodal Embeddings model, including optional retrieval-augmented generation (RAG), see [Multimodal search using Amazon Nova Multimodal Embeddings](https://docs.opensearch.org/latest/tutorials/vector-search/semantic-search/multimodal-search-nova/).
- For more information about connector options, including the unified connector, see the [Nova Multimodal Embeddings connector blueprint](https://github.com/opensearch-project/ml-commons/blob/main/docs/remote_inference_blueprints/bedrock_connector_nova_multimodal_model_blueprint.md).
- For more information about embedding purposes and input limits, see the [Nova Multimodal Embeddings request schema](https://docs.aws.amazon.com/nova/latest/userguide/embeddings-schema.html).

## Media credits

The example uses the following royalty-free media. The waves and night traffic videos were re-encoded at a lower resolution to fit the Nova input limits, the night traffic video was trimmed to 15 seconds, and both hot air balloon photos were cropped.

- Videos from Pexels: [hot air balloons at sunrise](https://www.pexels.com/video/39738136/), [fireworks](https://www.pexels.com/video/17735952/), [waves on a beach](https://www.pexels.com/video/26845906/), and [night traffic](https://www.pexels.com/video/11372816/)
- Photos from Unsplash: [rainbow hot air balloon](https://unsplash.com/photos/z0uSs-Q1EkI) by Aaron Jones, [hot air balloons at dawn](https://unsplash.com/photos/zhEk0x9OOhw) by Nicole Geri, [decorated tree](https://unsplash.com/photos/c2y_W3vx_wU) by Alexander Lunyov, [beach](https://unsplash.com/photos/vrAAqkEBbMM) by Peter Maged, and [empty street at night](https://unsplash.com/photos/8I-gdwRMw_M) by Fawazlul Rizqi

Have feedback or questions? Join the conversation on the [OpenSearch forum](https://forum.opensearch.org/).
