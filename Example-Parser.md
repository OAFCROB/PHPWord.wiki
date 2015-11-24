# PHP Word Parser 

``` php
    public function phpWord($modifiedFilename, $data)
    {
        $templateProcessor  = new TemplateProcessor($modifiedFilename);

        /** Get the array of data that is to be repeated */
        $repeaters = $data['repeatLine'];
        $photos    = $data['photos'];

        /** Unset the repeater & photo data to allow us to get the tags and replacment data from the array */
        unset($data['repeatLine']);
        unset($data['photos']);

        /** Seperate out the tags and replacement into two arrays for setting in the template */
        $tags        = array_keys($data);
        $replacement = array_values($data);

        /** Loop through the repeater and clone the rows that are required */
        foreach ($repeaters as $row) {
            /** Check that the clone tag and rows are set in the data. Also check that the clone tag exists within the
             *  template supplied. Remembering to get the template tags each time as they could be dynamically built. */
            if (isset($row['clone']) && isset($row['rows']) &&
                in_array(substr($row['clone'], 2, -1), $templateProcessor->getVariables())) {
                $templateProcessor->cloneRow($row['clone'], $row['rows']);
            }
        }

        /** All tags should exist within the template */
        $tagsUsedInTemplate = $templateProcessor->getVariables();

        /** Loop through the tags and insert any of the photos first */
        foreach ($photos as $key => $data) {
            if (in_array(substr($data['tag'], 2, -1), $tagsUsedInTemplate)) {
                $exploded = array_reverse(explode('/', $data['replacement']));
                $imgName = $exploded[0];
                $tempImgFile = false;
                /** If the image is not a JPG convert then recreate it as a JPG to be put in the docx. */
                if (strlen($data['replacement']) > 0) {
                    if (exif_imagetype($data['replacement']) != IMAGETYPE_JPEG) {
                        $imgName = explode('.', $imgName)[0].'.jpg';
                        $tempImgFile = sys_get_temp_dir().'/'.$imgName;
                        \Intervention\Image\Image::make($data['replacement'])->save($tempImgFile);
                    }
                    $templateProcessor->setImageValue($data['tag'], $imgName, $data['replacement']);
                } else {
                    $templateProcessor->setValue([$data['tag']], ['']);
                }

                /** Remove any temporary images  */
                if ($tempImgFile) {
                    unlink($tempImgFile);
                }
            }
        }

        /** Pass in the arrays of data to be set on the template */
        $templateProcessor->setValue($tags, $replacement);

        /** Output the docx file */
        $templateProcessor->saveAs($modifiedFilename);
    }

```