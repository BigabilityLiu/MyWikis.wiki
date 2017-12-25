### 简单的model的使用
```swift
func detecScene(image: CIImage) {
    answerLabel.text = "detecting scene"
    guard let model = try? VNCoreMLModel(for: MobileNet().model) else {
      fatalError("can not load Places ML model")
    }
    
    let request = VNCoreMLRequest(model: model) { [weak self] request, error in
      guard let results = request.results as? [VNClassificationObservation], let topResult = results.first else {
        fatalError("unexpected result type from VNCoreMLRequest")
      }
      print(results)
      let article = (self?.vowels.contains(topResult.identifier.first!))! ? "an" : "a"
      DispatchQueue.main.async { [weak self] in
        self?.answerLabel.text = "\(Int(topResult.confidence * 100)) it's \(article) \(topResult.identifier)"
      }
    }
    let handler = VNImageRequestHandler(ciImage: image)
    DispatchQueue.global(qos: .userInteractive).async {
      do {
        try handler.perform([request])
      } catch {
        print(error)
      }
    }
  }
```