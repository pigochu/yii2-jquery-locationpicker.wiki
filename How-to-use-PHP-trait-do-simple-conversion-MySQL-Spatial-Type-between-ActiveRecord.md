~~~php
<?php

namespace common\models;
use \yii\db\Expression;
/**
 * CoordinatesTrait
 *
 * @author pigo
 */
trait CoordinatesRecordTrait {
    
    /** @var float */
    public $latitude;
    
    /** @var float */ 
    public $longitude;
    
    private $_strCoordinates;
    
    public function beforeSave($insert) {
        if (parent::beforeSave($insert)) {
            list($latitude , $longitude) = explode(',' , $this->coordinates);
            $this->coordinates = new Expression("point({$latitude},{$longitude})");
            return true;
        } else {
            return false;
        }
    }
    
    public function afterSave ($insert, $changedAttributes) {
        parent::afterSave($insert, $changedAttributes);
        $this->coordinates = $this->_strCoordinates;
    }
    
    public function afterFind() {
        parent::afterFind();
        $this->coordinates = implode(',' , [$this->latitude , $this->longitude]);
    }

}

~~~