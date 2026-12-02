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
---

OpenSearch supports the Amazon Nova Multimodal Embeddings model on Amazon Bedrock. Nova embeds text, document images, images, video, and audio into a single semantic space. Because every content type shares the same vector space, a text description can be compared directly with a video or an image. This makes it possible to search media by what it shows, even when the media has no captions, tags, or other text.

Previously, multimodal search in OpenSearch covered text and images. With Nova, you can also index and search video and audio, using the same ingest pipelines and `neural` queries that you already use for semantic search.

In this post, we'll show you how to search a small stock media library by describing the content that you need.

## Example: Find stock footage by describing it

For this example, we created an index containing nine royalty-free files from free stock media libraries: four short videos (hot air balloons at sunrise, fireworks at night, waves on a beach, and night traffic) and five images (two hot air balloon photos, a decorated tree, a beach, and an empty street at night). Each document stores only a file name and the Nova embeddings generated from the media. There are no descriptions or tags, so every match is based on the content of the video or image.

The setup uses one Nova model for each modality and an ingest pipeline with one `text_embedding` processor for each media field:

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

When you index a document containing a Base64-encoded `video` or `image` field, the pipeline generates the embedding and then removes the original media. For the complete setup, including the model connectors and the index mapping, see the [tutorial](https://docs.opensearch.org/latest/tutorials/vector-search/semantic-search/multimodal-search-nova/).

### Search videos using text

The following query searches the video embeddings using a text description:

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

The fireworks video is the top result. The query searches only the video embeddings, not the file names, so the match comes entirely from the video content:

```json
"hits": [
  { "_id": "fireworks_night", "_score": 0.50169575, "_source": { "file": "fireworks_night.mp4" } },
  { "_id": "night_traffic_aerial", "_score": 0.38513654, "_source": { "file": "night_traffic_aerial.mp4" } },
  { "_id": "balloons_sunrise", "_score": 0.38390508, "_source": { "file": "balloons_sunrise.mp4" } }
]
```

### Search images using text

The same approach works for images. Searching the `image_embedding` field for "hot air balloon in the sky" returns both balloon photos as the top two results, and "a quiet road at night" returns the empty street. To search using an image, video, or audio file instead of text, pass the Base64-encoded file in `query_text` and use a model for that modality.

## Choosing an embedding purpose

Nova lets you set an `embeddingPurpose` for each request. For search, Nova recommends different purposes for the two sides of the search:

| Use | Purpose |
| :--- | :--- |
| Content that you index (any modality) | `GENERIC_INDEX` |
| Queries that search text | `TEXT_RETRIEVAL` |
| Queries that search images | `IMAGE_RETRIEVAL` |
| Queries that search document images | `DOCUMENT_RETRIEVAL` |
| Queries that search video | `VIDEO_RETRIEVAL` |
| Queries that search audio | `AUDIO_RETRIEVAL` |
| Queries that search a field containing mixed modalities | `GENERIC_RETRIEVAL` |

A `neural` query calls its model with the parameters configured in the model's connector, so the purpose can't be changed for each request. To follow this recommendation, register a separate query model, using the same connector settings but a retrieval purpose. In the preceding example, `your_text_to_video_query_model_id` is a text model that uses `VIDEO_RETRIEVAL`.

We compared the query models with the indexing models on our nine files. Both returned the correct file first for every query. The query models consistently produced a wider gap between the correct result and the next result. For the fireworks query, the top two scores were 0.502 and 0.385 using `VIDEO_RETRIEVAL`, compared with 0.426 and 0.375 using `GENERIC_INDEX`. In a small library, reusing the indexing model works. As your library grows and contains more similar content, query models can help separate close matches.

## Things to know

- **One model per modality**: Each Nova request accepts one content type, so you create a connector for each modality that you use. Starting with OpenSearch 3.5, you can instead use a single unified connector.
- **Media queries use `query_text`**: The `query_image` field doesn't work with Nova's per-modality connectors.
- **One format per connector**: Each connector specifies one image, video, or audio format. Convert your media to a single format or create a model for each format.
- **Input limits**: Synchronous requests accept up to 30 seconds of video or audio and up to 25 MB of inline content after Base64 encoding. Split longer files before ingestion.
- **Versions**: Nova support is available in OpenSearch 3.3 and later and in Amazon OpenSearch Service 2.17 and later. On Amazon OpenSearch Service, the dedicated audio pre-processing function requires version 3.3; for earlier versions, see the tutorial.

## Next steps

- To set up multimodal search with Nova step by step, including optional retrieval-augmented generation (RAG), see [Multimodal search using Amazon Nova Multimodal Embeddings](https://docs.opensearch.org/latest/tutorials/vector-search/semantic-search/multimodal-search-nova/).
- For all connector options, including the unified connector, see the [Nova Multimodal Embeddings connector blueprint](https://github.com/opensearch-project/ml-commons/blob/main/docs/remote_inference_blueprints/bedrock_connector_nova_multimodal_model_blueprint.md).
- For details about embedding purposes and input limits, see the [Nova embeddings request schema](https://docs.aws.amazon.com/nova/latest/userguide/embeddings-schema.html).

Have feedback or questions? Join the conversation on the [OpenSearch forum](https://forum.opensearch.org/).
